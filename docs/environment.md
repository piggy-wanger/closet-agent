# 电子衣柜（Magic Closet）— 环境变量清单

> 日期：2026-03-31  
> 状态：R2 ✅ 已验证 | 智谱 ✅ 已有 | iLoveAPI ✅ 已验证 | Resend ✅ 已验证

本文档列出项目所需的所有环境变量，按获取来源分类。

---

## 一、需要你手动获取的凭证（1 项）

### 1. Resend（1 项）— 邮件服务

| 变量名 | 说明 | 获取方式 |
|--------|------|---------|
| `RESEND_API_KEY` | Resend API Key | ✅ 已获取并验证 |

**获取步骤：**
1. 注册 Resend 账号：https://resend.com/signup
2. 创建 API Key
3. 免费额度：3000 封/月（V1 够用）
4. 添加发件域名（可选，不添加则用 Resend 默认 `onboarding@resend.dev`）

---

### 2. Cloudflare R2

| 变量名 | 说明 | 获取方式 |
|--------|------|---------|
| `R2_ACCOUNT_ID` | Cloudflare 账户 ID | [Cloudflare 控制台](https://dash.cloudflare.com) → 右侧栏 → Account ID | ✅ 已获取 |
| `R2_ACCESS_KEY_ID` | R2 API 令牌 Access Key ID | Cloudflare → R2 → 管理 R2 API 令牌 → 创建 API 令牌 | ✅ 已获取 |
| `R2_SECRET_ACCESS_KEY` | R2 API 令牌 Secret Access Key | 同上，创建时一次性展示 | ✅ 已获取 |
| `R2_BUCKET_NAME` | 存储桶名称 | Cloudflare → R2 → 创建存储桶 | ✅ 已获取（closet-agent） |
| `R2_S3_ENDPOINT` | R2 S3 API 端点（用于上传/签名） | 格式：`https://{ACCOUNT_ID}.r2.cloudflarestorage.com` | ✅ 可推导 |
| `R2_PUBLIC_URL` | R2 公开访问域名（缩略图用） | Cloudflare → R2 → 存储桶 → 设置 → 公开访问 | ✅ 已获取 |

**额外配置（非环境变量）：**
- `R2_PUBLIC_URL`：R2 自定义域名或公开访问 URL，用于缩略图公开访问

**获取步骤：**
1. 注册 Cloudflare 账号（免费）
2. 进入 R2 页面，创建存储桶
3. R2 免费额度：10GB 存储 + 10 万次/月读取（V1 够用）
4. 创建 API 令牌时，权限选择"对象读写"，指定存储桶
5. **Secret Access Key 只在创建时显示一次，务必保存好**

---

### 3. iLoveAPI（2 项）— 去背景服务

| 变量名 | 说明 | 获取方式 |
|--------|------|---------|
| `ILOVE_PUBLIC_KEY` | iLoveAPI 项目公钥 | ✅ 已获取并验证 |
| `ILOVE_SECRET_KEY` | iLoveAPI 项目密钥 | ✅ 已获取并验证 |

> `ILOVE_REGION` 可配置，默认 `eu`，无需获取。

**获取步骤：**
1. 注册 iLoveAPI 账号
2. 创建项目
3. 在项目设置中获取 public_key 和 secret_key
4. 免费额度：250 文件/月（当前剩余 249）
5. ✅ 连接测试已通过（Auth + Start 正常）
5. 详细文档：[remove-bg-guide.md](./remove-bg-guide.md)

---

## 二、已有凭证（1 项）

### 智谱 AI（2 项，共用同一个 Key）

| 变量名 | 说明 | 状态 |
|--------|------|------|
| `ZHIPU_VISION_API_KEY` | 智谱视觉识别 API Key | ✅ 已获取 |
| `ZHIPU_GLM_API_KEY` | 智谱搭配推荐 API Key | ✅ 已获取 |

> 两个 Key 值相同：`51086e8ce2004aae903d30507ae1f9ac.E4VUIFLYfvgzizKP`  
> 来源：[智谱开放平台](https://open.bigmodel.cn)

---

## 三、自生成凭证（1 项）

### JWT 密钥（1 项）

| 变量名 | 说明 | 获取方式 |
|--------|------|---------|
| `JWT_SECRET` | JWT 签名密钥 | 自己生成一个随机字符串 |

**生成方式：**
```bash
openssl rand -base64 32
```

> 生成一次保存好，后续部署到 Vercel 时填入环境变量。

---

## 四、无需凭证（1 项）

| 变量名 | 说明 | 备注 |
|--------|------|------|
| `OPEN_METEO_API_URL` | 天气 API 地址 | Open-Meteo 免费，无需 Key，默认值即可 |

---

## 五、按开发阶段需要的凭证

| 阶段 | 需要的凭证 |
|------|-----------|
| **阶段一（项目初始化）** | R2（4 项） |
| **阶段二（用户认证）** | JWT_SECRET（自生成）+ Resend（1 项） |
| **阶段四（AI 服务）** | iLoveAPI（2 项）+ 智谱（已有） |
| **阶段七（部署上线）** | 以上所有，填入 Vercel 环境变量 |

**建议获取顺序：**
1. R2（阶段一就需要）
2. Resend（阶段二前）
3. iLoveAPI（阶段四前）
4. JWT_SECRET（部署前生成即可）

---

## 六、环境变量清单（.env.local）

> ⚠️ 本文件包含密钥，**不要提交到 Git**。确保 `.gitignore` 包含 `.env*`。

```env
# ===== Database =====
DATABASE_URL=postgres://postgres:postgres@localhost:5432/closet_agent

# ===== Auth =====
JWT_SECRET=                           # 部署前执行 openssl rand -base64 32 生成
RESEND_API_KEY=re_XtF8AJz9_ChTzHx8HZQsHE6Ph1NzRQpVF

# ===== Storage (R2) =====
R2_ACCOUNT_ID=5f57674dd45e12481e7b53301095a4a1
R2_ACCESS_KEY_ID=fd0ff0eed3531b9a71cd275d81059245
R2_SECRET_ACCESS_KEY=b2e9a4e1452e50477e10a3e111e26d0873213952b159be9278806ed5a42ed3bc
R2_BUCKET_NAME=closet-agent
R2_S3_ENDPOINT=https://5f57674dd45e12481e7b53301095a4a1.r2.cloudflarestorage.com
R2_PUBLIC_URL=https://pub-c1d09880e95a4467966c85813effc167.r2.dev

# ===== AI Services =====
ILOVE_PUBLIC_KEY=project_public_f35abd94d14b4a03c07ecdb04942478e_aPaqB4936a4fdbc534f3c677a64fb97158b96
ILOVE_SECRET_KEY=secret_key_89b8f0fd01c29397fb29adf2f02c6c50_w_YWN696a02f32cf02eeecc71d9e967e0c222
ILOVE_REGION=eu

ZHIPU_VISION_API_KEY=51086e8ce2004aae903d30507ae1f9ac.E4VUIFLYfvgzizKP
ZHIPU_GLM_API_KEY=51086e8ce2004aae903d30507ae1f9ac.E4VUIFLYfvgzizKP

# ===== Weather =====
OPEN_METEO_API_URL=https://api.open-meteo.com
```
