# iLoveAPI 图片去背景集成指南

> 基于 docs/iloveapi-remove-background.md 整理  
> 日期：2026-03-31  
> 服务商：iLoveAPI（ilovepdf.com）

---

## 概述

iLoveAPI 提供图片去背景能力，工具名 `removebackgroundimage`，**无额外参数**，上传即处理。

- **认证**：JWT（2 小时过期）
- **免费额度**：每月 250 个文件
- **处理流程**：4 步（Start → Upload → Process → Download）
- **推荐集成方式**：服务端自签名 JWT + 同步等待（Process 请求阻塞直到处理完成）

---

## 处理流程

### Step 1: Start — 获取 Server 和 Task ID

```
GET https://api.ilovepdf.com/v1/start/removebackgroundimage/{region}
Authorization: Bearer {token}
```

| 参数 | 说明 |
|------|------|
| region | 地域：`eu`（欧洲）、`us`（美国）等 |

**响应：**
```json
{
  "server": "api6g.iloveimg.com",
  "task": "g27d4mrsg3ztmnzAgm5d...",
  "remaining_files": 250
}
```

### Step 2: Upload — 上传文件

```
POST https://{server}/v1/upload
Authorization: Bearer {token}
Content-Type: multipart/form-data
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| task | string | ✅ | Step 1 的 Task ID |
| file | File | ✅ | 图片文件（PNG/JPG/JPEG） |

**响应：**
```json
{ "server_filename": "808e4ed86d..." }
```

### Step 3: Process — 执行去背景（同步等待）

```
POST https://{server}/v1/process
Authorization: Bearer {token}
Content-Type: application/json
```

```json
{
  "task": "{task_id}",
  "tool": "removebackgroundimage",
  "files": [
    { "server_filename": "{server_filename}", "filename": "photo.jpg" }
  ]
}
```

**响应：**
```json
{
  "status": "TaskSuccess",
  "output_filesize": 43107,
  "timer": "4.818"
}
```

> 此请求阻塞等待处理完成（约 3-5 秒），不需要轮询。

### Step 4: Download — 下载结果

```
GET https://{server}/v1/download/{task}
Authorization: Bearer {token}
```

直接返回去背景后的 PNG 文件。

---

## 认证方案

**服务端推荐：自签名 JWT**

```typescript
import jwt from 'jsonwebtoken';

function getILoveAPIToken(): string {
  return jwt.sign(
    { public_key: process.env.ILOVE_PUBLIC_KEY },
    process.env.ILOVE_SECRET_KEY,
    { expiresIn: '2h' }
  );
}
```

- `public_key`：明文放入 JWT Payload，可暴露
- `secret_key`：仅服务端持有，用于 HMAC-SHA256 签名
- Token 有效期 2 小时，建议每次调用时生成新 Token

---

## 集成代码

```typescript
// src/ai/remove-bg.ts

import jwt from 'jsonwebtoken';

const REGION = process.env.ILOVE_REGION || 'eu';

function getToken(): string {
  return jwt.sign(
    { public_key: process.env.ILOVE_PUBLIC_KEY! },
    process.env.ILOVE_SECRET_KEY!,
    { expiresIn: '2h' }
  );
}

interface RemoveBgResult {
  imageBuffer: Buffer;  // 去背景后的 PNG
}

export async function removeBackground(imageBuffer: Buffer): Promise<RemoveBgResult> {
  const token = getToken();
  const headers = { Authorization: `Bearer ${token}` };

  // Step 1: Start
  const startRes = await fetch(
    `https://api.ilovepdf.com/v1/start/removebackgroundimage/${REGION}`,
    { headers }
  );
  const { server, task } = await startRes.json();

  // Step 2: Upload
  const uploadForm = new FormData();
  uploadForm.append('task', task);
  uploadForm.append('file', new Blob([imageBuffer]), 'clothing.jpg');

  const uploadRes = await fetch(`https://${server}/v1/upload`, {
    method: 'POST',
    headers,
    body: uploadForm,
  });
  const { server_filename } = await uploadRes.json();

  // Step 3: Process（同步等待）
  const processRes = await fetch(`https://${server}/v1/process`, {
    method: 'POST',
    headers: { ...headers, 'Content-Type': 'application/json' },
    body: JSON.stringify({
      task,
      tool: 'removebackgroundimage',
      files: [{ server_filename, filename: 'clothing.jpg' }],
    }),
  });
  const processResult = await processRes.json();

  if (processResult.status !== 'TaskSuccess') {
    throw new Error(`Remove background failed: ${processResult.status}`);
  }

  // Step 4: Download
  const downloadRes = await fetch(`https://${server}/v1/download/${task}`, { headers });
  const resultBuffer = Buffer.from(await downloadRes.arrayBuffer());

  return { imageBuffer: resultBuffer };
}
```

---

## 并行调用

与视觉识别并行（Promise.all），用原图识别：

```typescript
const [bgResult, classifyResult] = await Promise.all([
  removeBackground(imageBuffer),
  classifyImage(imageBuffer),
]);
```

总耗时约 3-5 秒（取最慢的那个），在 Vercel Serverless 10s 超时内。

---

## 错误处理

| 场景 | HTTP 状态 | 处理 |
|------|----------|------|
| 认证失败 | 401 | 检查 public_key / secret_key |
| 请求频繁 | 429 | 指数退避重试 |
| 参数错误 | 400 | 检查请求参数 |
| 处理失败 | 200 + status≠TaskSuccess | 返回原图，提示用户 |
| 超时 | — | 5 秒超时，返回原图降级 |

---

## 环境变量

```env
ILOVE_PUBLIC_KEY=project_public_xxx     # 项目公钥
ILOVE_SECRET_KEY=secret_key_xxx          # 项目密钥（仅服务端）
ILOVE_REGION=eu                          # 地域：eu / us
```

---

## 注意事项

- 去背景工具**无额外参数**，上传即处理
- 处理完成后文件 **2 小时自动删除**（免费套餐）
- 免费额度 **250 文件/月**，`remaining_files` 在 Start 响应中可查
- Token 有效期 2 小时，建议每次调用时生成
