# 电子衣柜（Magic Closet）— 任务拆解

> 版本：V1.0  
> 日期：2026-03-31  
> 前置文档：specification.md V1.1、architecture.md V1.1、review.md  
> 状态：待确认

---

## 目录

1. [任务依赖总览](#1-任务依赖总览)
2. [阶段一：项目初始化与基础设施](#阶段一项目初始化与基础设施)
3. [阶段二：用户体系与认证](#阶段二用户体系与认证)
4. [阶段三：核心数据与衣物管理](#阶段三核心数据与衣物管理)
5. [阶段四：AI 服务集成](#阶段四ai-服务集成)
6. [阶段五：搭配与穿搭](#阶段五搭配与穿搭)
7. [阶段六：每日推荐与天气](#阶段六每日推荐与天气)
8. [阶段七：PWA 与上线](#阶段七pwa-与上线)

---

## 1. 任务依赖总览

```
阶段一（基础设施）
  │
  ├──→ 阶段二（用户认证）
  │      │
  │      └──→ 阶段三（衣物管理）
  │             │
  │             ├──→ 阶段四（AI 服务）
  │             │      │
  │             │      ├──→ 阶段五（搭配与穿搭）
  │             │      │      │
  │             │      │      └──→ 阶段六（每日推荐）
  │             │      │             │
  │             │      │             └──→ 阶段七（PWA 上线）
  │             │      │
  │             │      └──→ 阶段七（PWA 上线）
  │             │
  │             └──→ 阶段七（PWA 上线）
  │
  └──→ 阶段七（PWA 上线）
```

**并行说明：**
- 阶段四（AI 服务）中的 T4.1（去背景）和 T4.2（视觉识别）可并行开发
- 阶段五的 T5.1（手动搭配）和 T5.2（AI 推荐）可并行（手动搭配不依赖 AI）
- 阶段三完成后，阶段四和阶段五的手动部分可并行启动

---

## 阶段一：项目初始化与基础设施

### T1.1 项目脚手架搭建

| 属性 | 说明 |
|------|------|
| 任务目标 | 初始化 Next.js 项目，配置开发环境 |
| 优先级 | P0 |
| 前置依赖 | 无 |
| 具体动作 | 1. `npx create-next-app` (App Router, TypeScript, Tailwind CSS)<br>2. 配置 ESLint + Prettier<br>3. 配置 Git（.gitignore、husky、commitlint）<br>4. 按照架构文档建立目录结构（src/app, src/components, src/services, src/ai, src/actions, src/types, src/constants, src/lib, src/hooks）<br>5. 安装核心依赖：prisma, @prisma/client, zod, react-hook-form, @hookform/resolvers, sharp, lucide-react |
| 验收标准 | 1. `npm run dev` 正常启动<br>2. 目录结构与 architecture.md 一致<br>3. ESLint 无报错 |

### T1.2 数据库初始化

| 属性 | 说明 |
|------|------|
| 任务目标 | 配置 Prisma + Vercel Postgres，完成首次迁移 |
| 优先级 | P0 |
| 前置依赖 | T1.1 |
| 具体动作 | 1. 安装 Prisma CLI<br>2. `prisma init`，配置 DATABASE_URL<br>3. 按照 architecture.md 中的 Prisma Schema 定义所有模型和枚举<br>4. 本地 PostgreSQL 执行 `prisma migrate dev`<br>5. 部署 Vercel Postgres，配置生产 DATABASE_URL<br>6. 生产环境执行 `prisma migrate deploy`<br>7. 配置 `src/lib/prisma.ts`（Prisma Client 单例） |
| 验收标准 | 1. 本地和生产数据库均可连接<br>2. 所有表和枚举已创建<br>3. Prisma Client 可正常查询 |
| 风险备注 | Vercel Postgres (Neon) 对 Prisma 的连接池有特殊配置要求，需设置 `pgbouncer` |

### T1.3 TypeScript 类型与常量定义

| 属性 | 说明 |
|------|------|
| 任务目标 | 定义所有枚举、类型、常量、Zod schema |
| 优先级 | P0 |
| 前置依赖 | T1.2 |
| 具体动作 | 1. `src/types/enums.ts` — Category, SubCategory, Color, Season, Occasion, Pattern, OutfitSource 枚举（与 specification.md 附录 A 完全一致）<br>2. `src/types/schemas.ts` — Zod 校验 schema（衣物创建/更新、搭配创建、穿搭记录等）<br>3. `src/constants/category.ts` — 大类和子类的枚举→中文名映射<br>4. `src/constants/color.ts` — 20 色色卡定义（枚举→中文名→覆盖范围）<br>5. `src/constants/tag.ts` — 季节/场景/图案的枚举→中文名映射<br>6. 导出类型供组件和服务层使用 |
| 验收标准 | 1. 所有枚举值与 specification.md 附录 A 完全一致<br>2. Zod schema 可正常校验数据<br>3. 中文名映射完整无遗漏 |

### T1.4 Cloudflare R2 存储配置

| 属性 | 说明 |
|------|------|
| 任务目标 | 配置 R2 私有桶，实现上传/下载/签名功能 |
| 优先级 | P0 |
| 前置依赖 | T1.1 |
| 具体动作 | 1. 创建 R2 bucket（私有访问）<br>2. 配置 R2 API Token<br>3. 实现 `src/lib/r2.ts`：<br>   - `generateUploadUrl(key)` — 生成预签名 PUT URL（有效期 5 分钟）<br>   - `getPublicUrl(key)` — 缩略图公开 URL<br>   - `getSignedUrl(key)` — 原图/去背景图签名 URL（有效期 1 小时）<br>   - `deleteObject(key)` — 删除文件<br>4. 配置存储路径规则：`public/{userId}/{itemId}/thumbnail.jpg` 和 `private/{userId}/{itemId}/original.jpg`<br>5. 配置 R2 自定义域名，公开路径通过域名访问 |
| 验收标准 | 1. 可生成预签名上传 URL 并成功上传文件<br>2. 缩略图可通过公开 URL 直接访问<br>3. 原图只能通过签名 URL 访问（未签名返回 403）<br>4. 文件删除功能正常 |

---

## 阶段二：用户体系与认证

### T2.1 用户注册与登录 API

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现邮箱+验证码登录/注册 |
| 前置依赖 | T1.3 |
| 优先级 | P0 |
| 前置依赖 | T1.2, T1.3 |
| 具体动作 | 1. 集成 Resend SDK（`resend` npm 包）<br>2. 实现 `src/services/auth.service.ts`：<br>   - `sendCode(email)` — 校验发送间隔（60s）、日限额（10次/天）、生成 6 位验证码、存入 Vercel KV（TTL 5 分钟）、发送邮件<br>   - `verifyCode(email, code)` — 校验验证码、查找或创建用户、生成 JWT<br>3. 实现 `src/actions/auth.actions.ts`：<br>   - `sendCodeAction(email)` — Server Action<br>   - `verifyCodeAction(email, code)` — Server Action，设置 httpOnly cookie |
| 验收标准 | 1. 正确发送验证码邮件<br>2. 正确验证码校验通过并返回 cookie<br>3. 错误验证码被拒绝<br>4. 60 秒内重复发送被拒绝<br>5. 验证码 5 分钟后过期 |
| 风险备注 | 需配置 Vercel KV；iOS PWA cookie 兼容性需真机测试 |

### T2.2 认证中间件

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现路由级鉴权，未登录跳转登录页 |
| 优先级 | P0 |
| 前置依赖 | T2.1 |
| 具体动作 | 1. 实现 `src/middleware.ts`：<br>   - 校验 httpOnly cookie 中的 JWT<br>   - `(app)` 路由组需要登录，未登录重定向 `/login`<br>   - `(auth)` 路由组已登录则重定向 `/closet`<br>2. 实现服务端获取当前用户工具函数 `getCurrentUser(cookie)` |
| 验收标准 | 1. 未登录访问 /closet 被重定向到 /login<br>2. 已登录访问 /login 被重定向到 /closet<br>3. Token 过期后重定向到 /login |

### T2.3 登录页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现手机号输入、验证码发送/输入、登录按钮 |
| 优先级 | P0 |
| 前置依赖 | T2.1 |
| 具体动作 | 1. 创建 `src/app/(auth)/login/page.tsx`<br>2. 邮箱输入框<br>3. 发送验证码按钮（60 秒倒计时）<br>4. 验证码输入框（6 位分格输入）<br>5. 登录按钮 + loading 状态<br>6. 错误提示（验证码错误、发送频繁等） |
| 验收标准 | 1. 正常登录流程走通<br>2. 倒计时正常显示<br>3. 错误状态有明确提示 |

### T2.4 默认成员创建

| 属性 | 说明 |
|------|------|
| 任务目标 | 注册时自动创建默认成员"我" |
| 优先级 | P0 |
| 前置依赖 | T2.1 |
| 具体动作 | 1. 在 `verifyCode` 流程中，创建用户后自动创建 Member（name: "我", isDefault: true）<br>2. 实现成员 CRUD 服务 `src/services/member.service.ts`<br>   - `getMembers(userId)` — 获取用户所有成员<br>   - `createMember(userId, name)` — 创建成员<br>   - `updateMember(memberId, userId, data)` — 更新成员信息<br>   - `deleteMember(memberId, userId)` — 删除成员（默认成员不可删除） |
| 验收标准 | 1. 新注册用户自动拥有一个默认成员"我"<br>2. 默认成员不可删除<br>3. 可创建/编辑/删除非默认成员<br>4. 删除成员时检查是否有关联衣物，提示影响 |

### T2.5 成员管理 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 成员列表、创建、编辑、删除 |
| 优先级 | P1 |
| 前置依赖 | T2.4 |
| 具体动作 | 1. 创建 `src/app/(app)/members/page.tsx`<br>2. 成员列表（卡片式展示，显示名称和衣物数量）<br>3. 添加成员弹窗（输入名称）<br>4. 编辑成员弹窗（修改名称）<br>5. 删除成员（二次确认，检查关联衣物） |
| 验收标准 | 1. 成员 CRUD 操作正常<br>2. 默认成员不显示删除按钮<br>3. 删除有关联衣物的成员有警告提示 |

---

## 阶段三：核心数据与衣物管理

### T3.1 衣物 Service 层

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现衣物的 CRUD 和筛选逻辑 |
| 优先级 | P0 |
| 前置依赖 | T1.2, T1.3, T2.2 |
| 具体动作 | 1. 实现 `src/services/item.service.ts`：<br>   - `createItem(userId, memberId, data)` — 创建衣物<br>   - `getItem(id, userId)` — 获取衣物详情<br>   - `listItems(userId, filters)` — 按成员/季节/大类/子类/颜色/图案筛选，分页<br>   - `updateItem(id, userId, data)` — 更新衣物属性<br>   - `deleteItem(id, userId)` — 软删除，检查搭配模板引用<br>2. 所有查询自动注入 userId 过滤（Prisma middleware）<br>3. memberId 引用时校验归属 |
| 验收标准 | 1. 衣物 CRUD 全流程正常<br>2. 筛选支持组合条件（成员 + 大类 + 季节等）<br>3. 分页正常（默认 20 条/页）<br>4. userId 隔离生效（用户 A 看不到用户 B 的数据） |

### T3.2 衣物上传流程（不含 AI）

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现图片上传到 R2 + 生成缩略图，不含 AI 调用 |
| 优先级 | P0 |
| 前置依赖 | T1.4, T3.1 |
| 具体动作 | 1. 实现 `src/actions/item.actions.ts`：<br>   - `requestUploadUrl(userId)` — 生成 R2 预签名上传 URL<br>   - `confirmUpload(userId, memberId, fileKey)` — 确认上传，生成缩略图（Sharp），创建衣物记录（属性暂填默认值）<br>2. 缩略图生成：宽 400px，等比缩放，质量 80%，JPEG<br>3. 缩略图存入公开路径，原图保留在私有路径 |
| 验收标准 | 1. 客户端可通过预签名 URL 上传图片到 R2<br>2. 上传后服务端自动生成缩略图<br>3. 缩略图可通过公开 URL 访问<br>4. 原图只能通过签名 URL 访问 |
| 风险备注 | Sharp 在 Vercel Serverless 环境需要额外配置（`@next/sharp` 或 standalone 模式） |

### T3.3 衣柜列表页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 网格/列表展示衣物，支持筛选和成员切换 |
| 优先级 | P0 |
| 前置依赖 | T3.1 |
| 具体动作 | 1. 创建 `src/app/(app)/closet/page.tsx`<br>2. 顶部：成员切换栏（横向滚动 Tab）<br>3. 筛选栏：大类、颜色、季节、图案（可展开/收起筛选面板，底部 sheet）<br>4. 衣物网格视图（默认 3 列缩略图）+ 列表视图切换<br>5. 无限滚动分页加载<br>6. 下拉刷新<br>7. 空状态引导（"还没有衣物，点击 + 添加"）<br>8. FAB 按钮：打开相机/相册选择 |
| 验收标准 | 1. 衣物列表正确展示<br>2. 成员切换正常，列表跟着切换<br>3. 筛选功能正常（可组合）<br>4. 滚动加载分页正常<br>5. 空状态有引导 |
| 可并行 | 可与 T3.2 并行开发 |

### T3.4 衣物详情/编辑页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 查看、编辑、删除衣物 |
| 优先级 | P0 |
| 前置依赖 | T3.1 |
| 具体动作 | 1. 创建 `src/app/(app)/item/[id]/page.tsx`<br>2. 衣物大图展示（可缩放）<br>3. 展示/编辑：大类、子类、颜色、季节、图案、品牌、备注<br>4. 颜色选择器（20 色色卡，单选）<br>5. 季节选择器（多选 checkbox）<br>6. 图案选择器（单选 radio）<br>7. 分类选择器（大类→子类联动）<br>8. 删除按钮（二次确认弹窗，提示引用关系）<br>9. 保存按钮 |
| 验收标准 | 1. 详情页正确展示所有属性<br>2. 编辑后数据正确持久化<br>3. 删除有关联模板的衣物有警告提示<br>4. 颜色/季节/图案选择器交互正常 |

### T3.5 添加衣物页 UI（不含 AI）

| 属性 | 说明 |
|------|------|
| 任务目标 | 拍照/选图 → 上传 → 手动填写属性 → 保存 |
| 优先级 | P0 |
| 前置依赖 | T3.2, T3.4 |
| 具体动作 | 1. 创建 `src/app/(app)/add/page.tsx`<br>2. 相机 + 相册双入口<br>3. 图片预览 + 裁剪/压缩（客户端压缩到 2MB 以内）<br>4. 属性填写表单（大类、子类、颜色、季节、图案、成员）<br>5. 上传进度显示<br>6. 保存/取消按钮<br>7. 上传失败重试 |
| 验收标准 | 1. 拍照和相册选择均正常<br>2. 图片压缩后上传成功<br>3. 手动填写属性并保存成功<br>4. 上传失败有重试提示 |

### T3.6 通用组件库搭建

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现可复用的基础 UI 组件 |
| 优先级 | P0 |
| 前置依赖 | T1.1 |
| 具体动作 | 1. `src/components/ui/` — Button, Input, Modal, BottomSheet, Toast, Loading, EmptyState, TabBar<br>2. `src/components/shared/` — ColorPicker（20 色色卡）, CategorySelector（大类→子类联动）, SeasonPicker（多选）, PatternPicker（单选）, OccasionPicker（单选）, ImageUploader（拍照/相册）, MemberSwitcher（成员切换栏）<br>3. Tailwind 主题配置：主色、圆角、间距等设计 token |
| 验收标准 | 1. 所有组件可独立使用<br>2. 支持移动端触摸交互<br>3. 样式统一、风格一致 |
| 可并行 | 可与 T1.2-T2.5 并行开发 |

---

## 阶段四：AI 服务集成

### T4.1 去背景服务

| 属性 | 说明 |
|------|------|
| 任务目标 | 封装去背景 REST API 调用 |
| 优先级 | P0 |
| 前置依赖 | T1.1 |
| 具体动作 | 1. 按照 [remove-bg-guide.md](./remove-bg-guide.md) 实现 `src/ai/remove-bg.ts`：<br>   - `removeBackground(imageBuffer: Buffer): Promise<Buffer>`<br>   - iLoveAPI 4 步流程：Start → Upload → Process → Download<br>   - JWT 自签名认证（public_key + secret_key）<br>2. 失败降级：返回原图，标记 `bgRemoved: false`<br>3. 超时控制：5 秒超时 |
| 验收标准 | 1. 按照 [remove-bg-guide.md](./remove-bg-guide.md) 完成 4 步调用<br>2. 失败时降级返回原图<br>3. 超时正常处理 |
| 可并行 | 与 T4.2 并行开发 |

### T4.2 视觉识别服务（智谱 REST API）

| 属性 | 说明 |
|------|------|
| 任务目标 | 封装智谱视觉识别 API，返回分类/颜色/标签 |
| 优先级 | P0 |
| 前置依赖 | T1.3 |
| 具体动作 | 1. 按照 [vision-guide.md](./vision-guide.md) 实现 `src/ai/vision.ts`：<br>   - `classify(imageBuffer: Buffer): Promise<ClassifyResult>`<br>   - 模型：`glm-4.6v-flash`，API 端点：`open.bigmodel.cn/api/paas/v4`<br>   - 图片以 Base64 编码传入<br>2. 按照 vision-guide.md 中的 System Prompt 实现 `src/ai/prompts/classify.ts`<br>3. 结果校验：所有字段是否在枚举范围内，非法值丢弃设为 null<br>4. 清理 markdown 代码块标记后再解析 JSON |
| 验收标准 | 1. 按照 [vision-guide.md](./vision-guide.md) 完成集成<br>2. Prompt 模板包含完整枚举列表<br>3. 结果校验逻辑正确（非法值被丢弃） |
| 可并行 | 与 T4.1 并行开发 |

### T4.3 AI 录入流程集成

| 属性 | 说明 |
|------|------|
| 任务目标 | 将去背景和视觉识别集成到添加衣物流程，并行调用 |
| 优先级 | P0 |
| 前置依赖 | T3.5, T4.1, T4.2 |
| 具体动作 | 1. 修改 `src/actions/item.actions.ts` 的 `confirmUpload`：<br>   - 上传完成后并行发起去背景 + 视觉识别（Promise.all）<br>   - 去背景使用原图，视觉识别也使用原图<br>   - 两个请求都返回后，将识别结果作为默认值返回<br>2. 修改添加衣物页 UI（T3.5）：<br>   - 上传后显示 loading 状态（"正在识别..."）<br>   - 识别完成后自动填充属性表单<br>   - 用户可修正后保存<br>   - 去背景失败时使用原图，提示用户<br>   - 识别失败时提示用户手动填写 |
| 验收标准 | 1. 上传后去背景和识别并行执行<br>2. 识别结果自动填充表单<br>3. 去背景失败降级正常<br>4. 识别失败用户可手动填写<br>5. 用户修正后保存成功 |

### T4.4 AI 调用成本控制

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现 AI 调用频率限制和用量监控 |
| 优先级 | P1 |
| 前置依赖 | T4.3 |
| 具体动作 | 1. 使用 Vercel KV 实现调用计数：<br>   - `ai:upload:{userId}:{date}` — 每日录入次数（上限 20）<br>   - `ai:recommend:{userId}:{date}` — 每日推荐次数（上限 10）<br>2. 超限时返回友好提示<br>3. 记录每次 AI 调用日志（模型、耗时、成功/失败） |
| 验收标准 | 1. 超限后 API 调用被拒绝<br>2. 提示信息友好<br>3. 调用计数准确 |

---

## 阶段五：搭配与穿搭

### T5.1 搭配模板 Service 层

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现搭配模板的 CRUD 和槽位校验 |
| 优先级 | P0 |
| 前置依赖 | T3.1 |
| 具体动作 | 1. 实现 `src/services/outfit.service.ts`：<br>   - `createTemplate(userId, memberId, data)` — 创建搭配模板<br>   - `getTemplate(id, userId)` — 获取模板详情（含关联衣物）<br>   - `listTemplates(userId, filters)` — 按成员/场景筛选<br>   - `updateTemplate(id, userId, data)` — 更新模板<br>   - `deleteTemplate(id, userId)` — 删除模板<br>2. 槽位校验：<br>   - UPPER/LOWER/SHOES/OUTERWEAR 各最多 1 件<br>   - ACCESSORY 最多 3 件<br>   - 至少 1 件衣物<br>   - 所有衣物必须属于同一成员 |
| 验收标准 | 1. 搭配模板 CRUD 正常<br>2. 超出数量限制被拒绝<br>3. 跨成员选衣被拒绝<br>4. 删除模板不影响穿搭记录 |

### T5.2 搭配模板列表页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 搭配模板卡片列表，按场景筛选 |
| 优先级 | P0 |
| 前置依赖 | T5.1 |
| 具体动作 | 1. 创建 `src/app/(app)/outfits/page.tsx`<br>2. 场景筛选栏（全部/休闲/商务/运动/正式/居家）<br>3. 成员切换（复用 T3.6 的 MemberSwitcher）<br>4. 搭配卡片：展示衣物缩略图组合 + 模板名称 + 场景标签<br>5. 空状态引导<br>6. FAB：创建搭配 |
| 验收标准 | 1. 列表正确展示搭配卡片<br>2. 场景筛选正常<br>3. 空状态有引导 |

### T5.3 搭配创建/编辑页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 按 slot 选择衣物组合，保存为搭配模板 |
| 优先级 | P0 |
| 前置依赖 | T5.1, T3.6 |
| 具体动作 | 1. 创建 `src/app/(app)/outfit/new/page.tsx` 和 `src/app/(app)/outfit/[id]/page.tsx`<br>2. 场景选择器（OccasionPicker，单选）<br>3. 按 slot 分区展示：<br>   - 上装位（必选 1 件）<br>   - 下装位（必选 1 件）<br>   - 鞋靴位（必选 1 件）<br>   - 外套位（可选 1 件）<br>   - 配饰位（可选最多 3 件）<br>4. 点击"+"打开衣物选择器（按大类筛选，从当前成员衣物中选）<br>5. 已选衣物可移除<br>6. 模板名称输入（可选）<br>7. 保存按钮 + AI 推荐按钮（AI 推荐按钮在 T5.4 实现） |
| 验收标准 | 1. 按 slot 正确选择衣物<br>2. 数量限制生效（上装/下装/鞋最多 1 件，配饰最多 3 件）<br>3. 跨成员衣物不可选择<br>4. 编辑已有模板正常 |
| 可并行 | 可与 T5.2 并行开发 |

### T5.4 AI 搭配推荐服务（智谱 GLM REST API）

| 属性 | 说明 |
|------|------|
| 任务目标 | 封装 GLM 搭配推荐 API |
| 优先级 | P0 |
| 前置依赖 | T1.3 |
| 具体动作 | 1. 按照 [recommend-guide.md](./recommend-guide.md) 实现 `src/ai/recommend.ts`：<br>   - `suggestOutfit(params): Promise<OutfitSuggestion[]>`<br>   - `suggestDailyOutfit(params): Promise<OutfitSuggestion[]>`<br>   - 模型：`glm-4.7-flash`，不开启思考模式<br>2. 按照 recommend-guide.md 中的 System Prompt 实现 `src/ai/prompts/recommend.ts`<br>3. 服务端校验：推荐方案中的衣物 ID 是否存在且属于当前成员<br>4. 槽位规则校验：推荐方案是否遵守数量限制（上装/下装/鞋各 1 件，配饰最多 3 件） |
| 验收标准 | 1. 按照 [recommend-guide.md](./recommend-guide.md) 完成集成<br>2. 服务端校验逻辑正确（非法 ID 被过滤）<br>3. 推荐方案遵守槽位数量限制 |
| 可并行 | 不依赖 T5.1-T5.3，可独立开发 |

### T5.5 AI 推荐集成到搭配创建页

| 属性 | 说明 |
|------|------|
| 任务目标 | 搭配创建页支持 AI 推荐并采用 |
| 优先级 | P0 |
| 前置依赖 | T5.3, T5.4 |
| 具体动作 | 1. 在搭配创建页添加"AI 推荐"按钮<br>2. 点击后调用推荐 API，传入当前成员衣物 + 可选偏好<br>3. 展示 2-3 个推荐方案（卡片式）<br>4. 每个方案显示推荐理由<br>5. "采用"按钮：将推荐衣物填充到对应 slot<br>6. 用户可在 AI 推荐基础上手动调整<br>7. loading 状态 + 超时处理（10s） |
| 验收标准 | 1. AI 推荐正常返回并展示<br>2. 采用方案正确填充到 slot<br>3. 可在推荐基础上手动调整<br>4. 超时/失败有友好提示 |

### T5.6 穿搭记录 Service 层

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现穿搭记录的创建、查询、快照生成 |
| 优先级 | P0 |
| 前置依赖 | T5.1 |
| 具体动作 | 1. 实现 `src/services/calendar.service.ts`：<br>   - `createOutfitLog(userId, memberId, data)` — 创建穿搭记录<br>   - `getOutfitLog(userId, memberId, date)` — 获取指定日期穿搭<br>   - `listOutfitLogs(userId, memberId, month)` — 获取某月所有穿搭记录<br>   - `updateOutfitLog(id, userId, data)` — 更新穿搭记录<br>2. 快照生成逻辑：保存时复制每件衣物的 thumbnailUrl、name、category、color 到 OutfitLogItem<br>3. name 生成规则：`{子类中文名} · {颜色中文名}`，如"衬衫 · 蓝色"；无子类时用大类中文名<br>4. 同一成员同一天重复记录为覆盖更新<br>5. 衣物删除不影响穿搭快照 |
| 验收标准 | 1. 穿搭记录创建正常，快照数据完整<br>2. name 生成规则正确<br>3. 同一天重复记录覆盖旧记录<br>4. 衣物删除后穿搭记录不受影响 |

### T5.7 穿搭记录页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 日历视图展示穿搭历史 + 记录今日穿搭 |
| 优先级 | P0 |
| 前置依赖 | T5.6 |
| 具体动作 | 1. 创建 `src/app/(app)/calendar/page.tsx`<br>2. 月历视图：有穿搭记录的日期显示标记<br>3. 点击日期：下方展示当日穿搭（衣物缩略图组合）<br>4. 今日高亮<br>5. "记录今日穿搭"按钮 → 跳转到穿搭记录创建页<br>6. 穿搭记录创建页：可从搭配模板一键引用或手动选衣<br>7. 穿搭记录编辑/删除 |
| 验收标准 | 1. 日历正确展示穿搭标记<br>2. 点击日期正确展示当日穿搭<br>3. 记录穿搭流程正常（从模板引用/手动选衣）<br>4. 编辑/删除正常 |

### T5.8 从模板创建穿搭的快照逻辑

| 属性 | 说明 |
|------|------|
| 任务目标 | 从搭配模板一键创建穿搭记录时，正确生成快照 |
| 优先级 | P0 |
| 前置依赖 | T5.6, T5.7 |
| 具体动作 | 1. 在穿搭记录创建页添加"从模板选择"入口<br>2. 展示搭配模板列表（当前成员的）<br>3. 选择模板后自动填充穿搭衣物（生成快照数据）<br>4. 用户可在此基础上增减衣物<br>5. 保存为穿搭记录 |
| 验收标准 | 1. 从模板创建的穿搭记录快照正确<br>2. 后续修改/删除模板不影响已创建的穿搭记录<br>3. 可在模板基础上调整 |

---

## 阶段六：每日推荐与天气

### T6.1 天气服务

| 属性 | 说明 |
|------|------|
| 任务目标 | 封装 Open-Meteo 天气 API |
| 优先级 | P0 |
| 前置依赖 | T1.1 |
| 具体动作 | 1. 实现 `src/services/weather.service.ts`：<br>   - `getWeather(lat, lon): Promise<WeatherInfo>`<br>   - `getWeatherByCity(city): Promise<WeatherInfo>`<br>2. 天气信息：温度、天气状况（晴/多云/雨等）、体感温度<br>3. 缓存：同一城市同一日缓存 1 小时（Vercel KV） |
| 验收标准 | 1. 正确获取天气数据<br>2. 缓存生效<br>3. 接口异常时返回默认值并提示 |
| 可并行 | 不依赖其他阶段，可提前开发 |

### T6.2 今日穿搭推荐页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 展示天气 + AI 推荐方案 + 手动选择入口 |
| 优先级 | P0 |
| 前置依赖 | T5.5, T5.6, T6.1 |
| 具体动作 | 1. 创建 `src/app/(app)/today/page.tsx`<br>2. 顶部：当前天气（温度 + 天气状况 + 城市名）<br>3. AI 推荐区域：2-3 个方案卡片，每个方案显示衣物缩略图 + 推荐理由<br>4. "采用此方案"按钮 → 自动保存为穿搭记录<br>5. "手动选择穿搭"按钮 → 跳转到穿搭创建页<br>6. loading 状态 + 空状态（今日已记录穿搭时显示"今日已记录"） |
| 验收标准 | 1. 天气正确展示<br>2. AI 推荐方案正确展示<br>3. 采用方案后正确保存为穿搭记录<br>4. 已有穿搭记录时正确提示 |

### T6.3 AI 每日穿搭推荐逻辑

| 属性 | 说明 |
|------|------|
| 任务目标 | 整合天气 + 历史穿搭 + GLM 生成每日推荐 |
| 优先级 | P0 |
| 前置依赖 | T5.4, T6.1 |
| 具体动作 | 1. 扩展 `suggestDailyOutfit` 方法：<br>   - 输入：当前成员衣物 + 当日天气 + 近 7 天穿搭记录<br>   - Prompt 策略：避免连续两天穿同一套、根据气温推荐合适季节的衣物<br>2. 用户位置获取：请求地理位置授权 → 获取经纬度 → 查天气<br>3. 备选：用户手动设置城市（Settings 页面） |
| 验收标准 | 1. 推荐方案考虑天气因素<br>2. 推荐方案避免与近 7 天重复<br>3. 位置获取失败时有手动设置城市入口 |

---

## 阶段七：PWA 与上线

### T7.1 PWA 配置

| 属性 | 说明 |
|------|------|
| 任务目标 | 配置 manifest、Service Worker、安装引导 |
| 优先级 | P1 |
| 前置依赖 | T3.3 |
| 具体动作 | 1. 配置 `public/manifest.json`：<br>   - 应用名、图标（192x192 + 512x512）、主题色、背景色、start_url、display: standalone<br>2. 集成 Service Worker（serwist/next）<br>3. 配置缓存策略：<br>   - App Shell：Cache First<br>   - 图片：Stale While Revalidate<br>   - API：Network First<br>   - 静态资源：Cache First<br>4. 添加到主屏幕引导（监听 `beforeinstallprompt`） |
| 验收标准 | 1. 可添加到手机桌面<br>2. 启动画面正常（图标 + 背景色）<br>3. 离线时可访问已缓存页面<br>4. 安装引导正常显示 |

### T7.2 主布局与底部导航

| 属性 | 说明 |
|------|------|
| 任务目标 | 实现主应用布局、底部 Tab 导航 |
| 优先级 | P0 |
| 前置依赖 | T2.2, T3.6 |
| 具体动作 | 1. 创建 `src/app/(app)/layout.tsx`：<br>   - 底部 TabBar：衣柜、搭配、日历、我的<br>2. TabBar 组件：4 个 Tab，当前页高亮，图标 + 文字<br>3. 路由跳转：使用 Next.js App Router 的 Link<br>4. 安全区适配（iOS 底部安全区域）<br>5. 顶部 Header：页面标题 + 可选操作按钮 |
| 验收标准 | 1. 4 个 Tab 正确切换<br>2. 当前页 Tab 高亮<br>3. iOS 安全区适配正常<br>4. 页面切换流畅 |

### T7.3 设置页 UI

| 属性 | 说明 |
|------|------|
| 任务目标 | 个人信息、城市设置、关于页 |
| 优先级 | P1 |
| 前置依赖 | T2.4, T6.1 |
| 具体动作 | 1. 创建 `src/app/(app)/settings/page.tsx`<br>2. 个人信息展示（邮箱脱敏）<br>3. 成员管理入口<br>4. 城市设置（手动选择/获取当前位置）<br>5. 关于页（版本号、隐私政策）<br>6. 退出登录 |
| 验收标准 | 1. 各设置项正常展示和操作<br>2. 城市设置可手动选择<br>3. 退出登录清除 cookie 并跳转登录页 |

### T7.4 联调测试

| 属性 | 说明 |
|------|------|
| 任务目标 | 全流程联调，修复集成问题 |
| 优先级 | P0 |
| 前置依赖 | T3.5, T5.5, T6.2 |
| 具体动作 | 1. 完整流程测试：注册 → 添加衣物（含 AI）→ 创建搭配（含 AI）→ 记录穿搭 → 查看日历 → 每日推荐<br>2. 多成员切换测试<br>3. 筛选组合测试<br>4. 数据隔离测试（多用户）<br>5. 异常场景测试：网络断开、AI 超时、上传失败、验证码过期<br>6. iOS Safari + Android Chrome 测试 |
| 验收标准 | 1. 核心流程全部走通<br>2. 无阻塞性 bug<br>3. 异常场景有友好提示 |

### T7.5 Vercel 部署上线

| 属性 | 说明 |
|------|------|
| 任务目标 | 部署到 Vercel 并验证生产环境 |
| 优先级 | P0 |
| 前置依赖 | T7.4 |
| 具体动作 | 1. 配置 Vercel 项目（环境变量、域名）<br>2. 部署生产环境<br>3. 执行数据库迁移<br>4. 配置 Vercel KV<br>5. 验证生产环境核心流程<br>6. 配置错误监控（Sentry，P1 可延后） |
| 验收标准 | 1. 生产环境可正常访问<br>2. 核心流程走通<br>3. 环境变量配置完整 |

---

## 任务统计

| 阶段 | 任务数 | P0 | P1 |
|------|--------|----|----|
| 阶段一：项目初始化 | 4 | 4 | 0 |
| 阶段二：用户认证 | 5 | 4 | 1 |
| 阶段三：衣物管理 | 6 | 5 | 1 |
| 阶段四：AI 服务 | 4 | 3 | 1 |
| 阶段五：搭配与穿搭 | 8 | 7 | 1 |
| 阶段六：每日推荐 | 3 | 3 | 0 |
| 阶段七：PWA 上线 | 5 | 4 | 1 |
| **合计** | **35** | **30** | **5** |

---

## 关键路径

```
T1.1 → T1.2 → T1.3 → T2.1 → T2.2 → T3.1 → T3.5 → T4.3 → T5.3 → T5.5 → T6.2 → T7.4 → T7.5
```

**关键路径上的任务不可延期，其他任务可根据资源情况并行。**

---

## P1 可延后任务（V1.1）

| 任务 | 延后理由 |
|------|---------|
| T2.5 成员管理 UI | 可先在设置页简单实现，后续独立优化 |
| T3.6 通用组件库 | 可边做边抽，不必提前完整搭建 |
| T4.4 AI 调用成本控制 | 早期用户量小，可后补 |
| T7.1 PWA 配置 | 核心功能跑通后再加 PWA 支持 |
| T7.3 设置页 UI | 可先做最小可用版本 |
