# 电子衣柜（Magic Closet）开发工作流

> 基于 docs/ 下已有文档（specification.md、architecture.md、review.md、tasks.md、environment.md）执行。

---

## 角色分工

| 角色 | 谁 | 职责 |
|------|-----|------|
| 编排层（玄武） | thinktank | 拆解任务、写 prompt、派 Agent、监控状态、审查 Review、失败重试 |
| 执行层 | Claude Code（ACP） | 写代码、跑测试、提交 PR |
| Review 层 | Codex review + Gemini review | 双 Review：Codex 自带 review + Gemini 2.5 Flash 补充审查 |
| 人类 | 旧青年 | 人工 Review 合并、关键决策、提供凭证 |

> 分工理由：
> - Claude Code 写代码能力强，适合执行
> - Codex 自带 `codex review` 能发现边界情况、逻辑错误、竞态条件
> - Gemini 2.5 Flash 作为第二双眼睛，补充不同视角
> - 编排+执行+审查三层分离，互相独立

---

## 前置准备

### Step 0: 初始化

```bash
cd /home/bowie/projects/closet-agent
git init
# .gitignore（Next.js 标准 + .env*）
# README.md
# 复制 environment.md 中的值到 .env.local
# 初始提交
```

### Step 0.5: PostgreSQL 本地环境

```bash
sudo service postgresql start
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres';"
sudo -u postgres createdb closet_agent
```

验证：`psql -h localhost -U postgres -d closet_agent -c "SELECT version();"`

---

## 完整工作流（8 步）

### Step 1: 阶段规划

每个阶段开始前：
1. 阅读对应阶段的 tasks.md 任务项
2. 确认所有前置任务已完成
3. 确认该阶段所需环境变量已就绪
4. 拆成 1-3 个独立 Codex 任务，每个有明确验收标准
5. 生成精确的 Codex prompt

**prompt 包含：**
- 具体目标（要做什么）
- 技术要求（怎么做，参考哪个文档的哪个章节）
- 文件路径（代码放哪里）
- 验收标准（怎么算做完）
- 已有代码约束（不能改什么）

### Step 2: 启动代理

```bash
# 1. 从 main 创建 worktree + 分支
cd /home/bowie/projects/closet-agent
git worktree add ../closet-agent-{task-name} -b feat/{task-name} main

# 2. 在 worktree 中安装依赖
cd ../closet-agent-{task-name}
cp ../closet-agent/.env.local .env.local
npm install

# 3. 通过 ACP 派任务给 coder
# sessions_spawn → runtime: "acp" → task: "{prompt}"
```

**关键特性：**
- 每个任务在独立 worktree 工作
- 不共享 worktree，避免冲突
- Agent 只拿到最小上下文，不过度塞信息

### Step 3: 监控

设置 cron 任务，每 10 分钟检查状态：

```
检查内容：
- ACP session 是否还活着？
- worktree 中是否有新 commit？
- 是否创建了 PR？
- npm run build 是否通过？
- 如果失败：是否需要重启？（最多重试 3 次）
```

状态记录到 `docs/agent-status.json`。

### Step 4: Agent 提交 PR

Agent 完成后：
```bash
cd /home/bowie/projects/closet-agent-{task-name}
git add .
git commit -m "feat: {描述}"
git push origin feat/{task-name}
gh pr create --fill
```

**PR 创建 ≠ 完成。** 完成定义 = 通过下方所有检查。

### Step 5: 双 Review

**Review 1: Codex review**
```bash
cd /home/bowie/projects/closet-agent-{task-name}
codex review --uncommitted --base main "Review this PR。
检查:
1. 逻辑错误、边界情况
2. 错误处理是否完善
3. TypeScript 类型安全
4. 是否符合 docs/specification.md 和 docs/architecture.md
5. 安全问题（SQL注入、XSS、未鉴权等）
6. Prisma 使用是否正确（多租户过滤）
对每个问题说明 severity、file、line、description。
末尾输出 REVIEW_SUMMARY:PASS 或 REVIEW_SUMMARY:FAIL。"
```

**Review 2: Gemini 补充 review**
```bash
cd /home/bowie/projects/closet-agent-{task-name}
git diff main | gemini -m gemini-2.5-flash -p "作为资深 Next.js 架构师 review 这段 diff，关注：
1. 逻辑错误、边界情况
2. React 性能（不必要渲染、useEffect 依赖）
3. TypeScript 类型安全
4. Prisma 查询是否正确
给出改进建议，末尾输出 PASS 或 FAIL。"
```

**通过标准：**
- ✅ Codex review 无 critical/major 问题
- ✅ Gemini review PASS

### Step 6: CI 测试

```bash
cd /home/bowie/projects/closet-agent-{task-name}
npm run build
npm run lint
```

额外规则：如果改了 UI，PR 描述必须附截图。

### Step 7: 人工 Review

所有自动检查通过后，通知旧青年：
```
PR #{number} 准备好了。
- CI ✅
- Code Review ✅
- 截图: [如有]
```

### Step 8: 合并与清理

```bash
gh pr merge {pr_number} --merge

cd /home/bowie/projects/closet-agent
git pull origin main
git worktree remove ../closet-agent-{task-name}
git branch -d feat/{task-name}
```

---

## 失败处理（Ralph Loop）

失败时不重复同样 prompt，而是根据错误信息调整：

```
❌ 坏例子：
"实现登录功能"

✅ 好例子：
"实现登录功能。上次 build 失败原因是 Prisma Client 导入路径错误。
修正：
1. 使用 `@/lib/prisma` 而不是 `@prisma/client` 直接导入
2. 确保 middleware.ts 中的 cookie 解析使用 jose 而不是手动 base64
3. Server Action 返回值要符合 Next.js 14 的 Form Action 协议"
```

**重试上限：3 次。** 超过则暂停，报告旧青年。

---

## 阶段执行顺序

严格按 tasks.md 依赖关系执行：

```
阶段一（T1.1→T1.2→T1.3, T1.4 可与 T1.2 并行）
  │
  └──→ 阶段二（T2.1→T2.2/T2.3 并行→T2.4）
         │
         └──→ 阶段三（T3.1→T3.2→T3.3→T3.4→T3.5）
                │
                ├──→ 阶段四（T4.1/T4.2 并行→T4.3/T4.4）
                │      │
                │      ├──→ 阶段五（T5.1→T5.2→T5.3）
                │      │      │
                │      │      └──→ 阶段六（T6.1→T6.2）
                │      │             │
                │      │             └──→ 阶段七（T7.1→T7.2→T7.3）
                │      │
                │      └──→ 阶段七
                │
                └──→ 阶段七
```

**可并行的任务：**
- T1.4（R2）可与 T1.2（数据库）并行
- T2.2（中间件）和 T2.3（登录 UI）可并行
- T4.1（去背景）和 T4.2（视觉识别）可并行
- T5.1（手动搭配）不依赖 AI，可与阶段四并行

---

## 阶段环境变量检查清单

| 阶段 | 需要的环境变量 | 状态 |
|------|--------------|------|
| 一 | DATABASE_URL, R2_* | ✅ 全部就绪 |
| 二 | JWT_SECRET, RESEND_API_KEY | ✅ 全部就绪 |
| 三 | 无额外变量 | ✅ |
| 四 | ILOVE_PUBLIC_KEY, ILOVE_SECRET_KEY, ZHIPU_VISION_API_KEY | ✅ 全部就绪 |
| 五 | ZHIPU_GLM_API_KEY | ✅ 已就绪 |
| 六 | OPEN_METEO_API_URL | ✅ 默认值即可 |
| 七 | 无额外变量 | ✅ |

> 所有环境变量已就绪，无阻塞项。

---

## 通信协议

| 事件 | 通知对象 | 方式 |
|------|---------|------|
| 阶段开始 | 旧青年 | 告知即将做什么 + 预估 |
| Agent 启动 | 内部 | 记录到 agent-status.json |
| 监控发现问题 | 旧青年 | 主动告知 |
| PR 创建 | 旧青年 | 通知 PR 链接 |
| Review 完成 | 旧青年 | 通知结果 |
| 等待人工 Review | 旧青年 | 提醒，附 PR 链接 |
| 阶段完成 | 旧青年 | 汇总报告 |

---

## 状态追踪

### docs/agent-status.json
```json
{
  "agents": [
    {
      "id": "t1.1-scaffold",
      "worktree": "/home/bowie/projects/closet-agent-t1.1-scaffold",
      "branch": "feat/t1.1-scaffold",
      "status": "running",
      "prNumber": null,
      "startedAt": "2026-04-01T00:00:00+08:00",
      "retries": 0
    }
  ],
  "lastChecked": "2026-04-01T00:10:00+08:00"
}
```

### 监控 Cron Job
```
名称: closet-agent-monitor
频率: 每 10 分钟
检查:
  1. 扫描 agent-status.json
  2. 对每个 running agent:
     a. worktree 目录是否存在 → 如果不存在，标记 failed
     b. gh pr list --head {branch} → 有 PR 则标记 reviewing
     c. git log --oneline -5 → 检查新提交
  3. 对 failed agent: retries < 3 则用改进 prompt 重启，否则通知旧青年
  4. 更新 agent-status.json
```

---

## 风险与应对

| 风险 | 应对 |
|------|------|
| Codex 卡住 | cron 监控检测，kill 并重试 |
| worktree 冲突 | 每个任务独立分支，不共享 |
| build 失败 | Ralph Loop 带错误信息重试 |
| Prisma migrate 冲突 | 主仓库始终先 pull 再创建 worktree |
| iOS PWA cookie 问题 | T2 阶段后真机验证 |
| AI 服务质量不达标 | 搭配推荐 POC 验证后再进入阶段五 |
| Resend 仅能发送到注册邮箱 | V1 限制：只允许 Gmail 注册，后续验证域名后开放 |
