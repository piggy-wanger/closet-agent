# 电子衣柜（closet-agent）— 技术架构方案

> 版本：V1.1  
> 日期：2026-03-31  
> 配套规范：specification.md V1.1  
> 评审记录：review.md  
> 状态：AI 服务已确认（iLoveAPI + 智谱），可进入任务拆解执行

---

## 目录

1. [整体架构](#1-整体架构)
2. [目录结构](#2-目录结构)
3. [数据层方案](#3-数据层方案)
4. [AI 服务层方案](#4-ai-服务层方案)
5. [图片存储方案](#5-图片存储方案)
6. [认证方案](#6-认证方案)
7. [界面层方案](#7-界面层方案)
8. [PWA 方案](#8-pwa-方案)
9. [部署方案](#9-部署方案)

---

## 1. 整体架构

### 1.1 架构概览

```
┌─────────────────────────────────────────────────┐
│                   客户端 (PWA)                    │
│           Next.js App Router (React)             │
│  ┌─────────┐ ┌──────────┐ ┌──────────────────┐  │
│  │ Pages   │ │ UI Comps │ │ Service Worker   │  │
│  └────┬────┘ └──────────┘ └──────────────────┘  │
├───────┼──────────────────────────────────────────┤
│       │         Next.js Server                   │
│  ┌────▼──────────────────────────────────┐       │
│  │        API Routes (Route Handlers)    │       │
│  └──┬────┬────┬────┬────┬───────────────┘       │
│     │    │    │    │    │                        │
│  ┌──▼──┐┌▼──┐┌▼──┐┌▼──┐┌▼──────────┐          │
│  │Auth ││Item││Out.││Mem.││AI Service│          │
│  │Svc  ││Svc ││Svc ││Svc ││  Layer   │          │
│  └──┬──┘└┬──┘└┬──┘└┬──┘└┬────┬────┘          │
├─────┼────┼────┼────┼────┼────┼─────────────────┤
│     │    │    │    │    │    │   External      │
│  ┌──▼──┐┌▼──┐┌▼──┐┌▼──┐┌▼──┐┌▼──────┐        │
│  │Postg││ R2 ││Mail││RmBg││识别  ││GLM    │        │
│  │resql││    ││Resnd││    ││     ││推荐   │        │
│  └─────┘└────┘└────┘└────┘└─────┘└───────┘        │
└──────────────────────────────────────────────────┘
```

### 1.2 分层原则

| 层 | 职责 | 规则 |
|----|------|------|
| Pages | 页面路由、数据获取（Server Components） | 不写业务逻辑，只做组装和调用 |
| UI Components | 纯展示组件、交互组件 | 不直接调 API，通过 hooks 或 props |
| API Routes | 请求校验、权限校验、调用 Service | 不写具体业务实现，只做编排 |
| Services | 业务逻辑实现 | 可被 API Route 或 Server Action 调用 |
| AI Service Layer | AI 调用封装 | 统一接口，屏蔽具体服务商差异 |
| Data Layer | Prisma ORM | 数据访问的唯一入口 |

### 1.3 调用规则

- **客户端 → 服务端**：Server Actions 优先（表单提交、数据变更），API Routes 用于非 Next.js 客户端或需要精细控制的场景
- **服务端 → 外部服务**：通过 Service Layer 封装，不直接在 API Route 中调用
- **所有数据变更**：走 Server Actions，不走直接 API 调用（保证一致性）

---

## 2. 目录结构

```
closet-agent/
├── docs/                        # 文档
│   ├── requirements.md
│   └── specification.md
├── public/                      # 静态资源（PWA icons、manifest）
├── src/
│   ├── app/                     # Next.js App Router
│   │   ├── (auth)/              # 认证相关页面（无需登录）
│   │   │   ├── login/
│   │   │   └── layout.tsx
│   │   ├── (app)/               # 主应用页面（需要登录）
│   │   │   ├── layout.tsx       # 主布局（底部导航）
│   │   │   ├── closet/          # 衣柜（衣物列表）
│   │   │   ├── item/            # 衣物详情/编辑
│   │   │   ├── add/             # 添加衣物（拍照录入）
│   │   │   ├── outfits/         # 搭配模板列表
│   │   │   ├── outfit/          # 搭配创建/编辑
│   │   │   ├── calendar/        # 穿搭日历
│   │   │   ├── today/           # 今日穿搭/推荐
│   │   │   ├── members/         # 成员管理
│   │   │   └── settings/        # 设置
│   │   ├── api/                 # API Routes（补充用）
│   │   ├── layout.tsx           # 根布局
│   │   └── globals.css
│   ├── components/
│   │   ├── ui/                  # 基础 UI 组件（Button、Input、Modal...）
│   │   ├── closet/              # 衣柜相关组件
│   │   ├── outfit/              # 搭配相关组件
│   │   ├── calendar/            # 日历相关组件
│   │   └── shared/              # 通用组件（图片选择器、标签选择器等）
│   ├── lib/
│   │   ├── prisma.ts            # Prisma Client 单例
│   │   ├── r2.ts                # R2 客户端封装
│   │   └── utils.ts             # 通用工具函数
│   ├── services/                # 业务服务层
│   │   ├── auth.service.ts
│   │   ├── item.service.ts
│   │   ├── outfit.service.ts
│   │   ├── member.service.ts
│   │   └── calendar.service.ts
│   ├── ai/                      # AI 服务层
│   │   ├── remove-bg.ts         # 去背景服务
│   │   ├── vision.ts            # 视觉识别（智谱 REST API）
│   │   ├── recommend.ts         # 搭配推荐（智谱 GLM REST API）
│   │   └── prompts/             # Prompt 模板
│   │       ├── classify.ts      # 分类识别 prompt
│   │       └── recommend.ts     # 搭配推荐 prompt
│   ├── actions/                 # Server Actions
│   │   ├── auth.actions.ts
│   │   ├── item.actions.ts
│   │   ├── outfit.actions.ts
│   │   ├── member.actions.ts
│   │   └── calendar.actions.ts
│   ├── hooks/                   # 客户端 hooks
│   ├── types/                   # TypeScript 类型定义
│   │   ├── enums.ts             # 枚举定义（与 spec 一致）
│   │   └── schemas.ts           # 数据 schema（zod）
│   ├── constants/               # 常量（色卡、分类、标签等）
│   └── middleware.ts            # 认证中间件
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 3. 数据层方案

### 3.1 数据库选型

- **Vercel 阶段**：Vercel Postgres（基于 Neon）
- **VPS 阶段**：自部署 PostgreSQL 或 Supabase
- **ORM**：Prisma，管理 schema 和迁移

选 Vercel Postgres 的理由：Vercel 生态集成好，免费额度够 V1，Prisma 兼容。

### 3.2 Prisma Schema

```prisma
// ==================== 枚举定义 ====================

enum Category {
  UPPER
  LOWER
  UNDERWEAR
  SHOES
  OUTERWEAR
  ACCESSORY
}

enum SubCategory {
  // 上装
  TSHIRT
  SHIRT
  BLOUSE
  SWEATSHIRT
  HOODIE
  SWEATER
  TANK
  POLO
  // 下装
  TROUSERS
  WIDE_PANTS
  SHORTS
  LEGGINGS
  SKIRT
  DRESS
  // 贴身衣物
  BRA
  UNDERPANTS
  SOCKS
  STOCKINGS
  // 鞋靴
  SNEAKERS
  LEATHER
  HEELS
  FLATS
  SANDALS
  BOOTS
  // 外套
  JACKET
  COAT
  DOWN
  PUFFER
  BLAZER
  CARDIGAN
  // 配饰
  HAT
  SCARF
  BAG
  BELT
  SUNGLASSES
  EARRINGS
  NECKLACE
  RING
  HAIR_ACCESSORY
}

enum Color {
  WHITE
  BLACK
  LIGHT_GRAY
  DARK_GRAY
  RED
  BLUE
  NAVY
  GREEN
  ARMY_GREEN
  YELLOW
  ORANGE
  PURPLE
  PINK
  BROWN
  BEIGE
  KHAKI
  BURGUNDY
  PALE_YELLOW
  PATTERNED
  MULTI
}

enum Season {
  SPRING
  SUMMER
  AUTUMN
  WINTER
}

enum Occasion {
  CASUAL
  BUSINESS
  SPORT
  FORMAL
  HOME
}

enum Pattern {
  SOLID
  STRIPED
  PLAID
  PRINTED
}

enum OutfitSource {
  MANUAL
  AI
  TEMPLATE
}

// ==================== 模型定义 ====================

model User {
  id           String   @id @default(cuid())
  email        String   @unique   // 邮箱（唯一）
  members      Member[]
  items        ClothingItem[]
  templates    OutfitTemplate[]
  outfitLogs   OutfitLog[]
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}

model Member {
  id           String   @id @default(cuid())
  userId       String
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  name         String
  avatar       String?
  isDefault    Boolean  @default(false)
  items        ClothingItem[]
  templates    OutfitTemplate[]
  outfitLogs   OutfitLog[]
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  @@index([userId])
}

model ClothingItem {
  id           String      @id @default(cuid())
  userId       String
  user         User        @relation(fields: [userId], references: [id], onDelete: Cascade)
  memberId     String
  member       Member      @relation(fields: [memberId], references: [id], onDelete: Cascade)
  category     Category
  subCategory  SubCategory?
  primaryColor Color
  seasons      Season[]
  pattern      Pattern
  imageUrl     String
  thumbnailUrl String
  brand        String?
  note         String?
  createdAt    DateTime    @default(now())
  updatedAt    DateTime    @updatedAt

  templateItems OutfitTemplateItem[]
  logItems      OutfitLogItem[]

  @@index([userId])
  @@index([memberId])
  @@index([category])
  @@index([primaryColor])
}

model OutfitTemplate {
  id           String             @id @default(cuid())
  userId       String
  user         User               @relation(fields: [userId], references: [id], onDelete: Cascade)
  memberId     String
  member       Member             @relation(fields: [memberId], references: [id], onDelete: Cascade)
  name         String?
  occasion     Occasion
  items        OutfitTemplateItem[]
  source       OutfitSource
  createdAt    DateTime           @default(now())
  updatedAt    DateTime           @updatedAt

  @@index([userId])
  @@index([memberId])
}

model OutfitTemplateItem {
  id             String          @id @default(cuid())
  templateId     String
  template       OutfitTemplate  @relation(fields: [templateId], references: [id], onDelete: Cascade)
  clothingItemId String
  clothingItem   ClothingItem    @relation(fields: [clothingItemId], references: [id])
  slot           Category

  @@unique([templateId, clothingItemId])
  @@index([templateId])
}

model OutfitLog {
  id           String          @id @default(cuid())
  userId       String
  user         User            @relation(fields: [userId], references: [id], onDelete: Cascade)
  memberId     String
  member       Member          @relation(fields: [memberId], references: [id], onDelete: Cascade)
  date         DateTime        @db.Date
  items        OutfitLogItem[]
  source       OutfitSource
  templateId   String?
  template     OutfitTemplate? @relation(fields: [templateId], references: [id])
  weatherInfo  Json?
  note         String?
  createdAt    DateTime        @default(now())

  @@unique([userId, memberId, date])
  @@index([userId])
  @@index([memberId])
  @@index([date])
}

model OutfitLogItem {
  id             String   @id @default(cuid())
  outfitLogId    String
  outfitLog      OutfitLog @relation(fields: [outfitLogId], references: [id], onDelete: Cascade)
  clothingItemId String
  thumbnailUrl   String
  name           String
  category       Category
  slot           Category
  color          Color

  @@index([outfitLogId])
}
```

### 3.3 数据库迁移策略

- 开发阶段：`prisma migrate dev`，本地 PostgreSQL
- 部署阶段：`prisma migrate deploy`
- Vercel Postgres → VPS PostgreSQL 迁移时：`prisma migrate` 兼容，导出数据 + 导入即可

### 3.4 多租户数据隔离

- Prisma middleware 层加全局 userId 过滤，所有查询自动注入 `where: { userId }`
- 服务层所有写入操作以 userId 为强过滤条件
- memberId 引用时必须二次校验归属（该 member 确实属于当前 userId）
- 防止越权写入和越权读取

---

## 4. AI 服务层方案

> 详细接入文档：
> - 去背景：[remove-bg-guide.md](./remove-bg-guide.md)（iLoveAPI `removebackgroundimage`）
> - 视觉识别：[vision-guide.md](./vision-guide.md)（智谱 `glm-4.6v-flash`）
> - 搭配推荐：[recommend-guide.md](./recommend-guide.md)（智谱 `glm-4.7-flash`）

### 4.1 整体设计

```
src/ai/
├── remove-bg.ts      # 去背景（iLoveAPI）
├── vision.ts          # 视觉识别（智谱 glm-4.6v-flash）
├── recommend.ts       # 搭配推荐（智谱 glm-4.7-flash）
└── prompts/
    ├── classify.ts    # 分类识别 prompt
    └── recommend.ts   # 搭配推荐 prompt
```

所有 AI 调用统一封装，通过接口抽象。

### 4.2 服务汇总

| 服务 | 模型/工具 | API 端点 | 详细文档 |
|------|----------|---------|---------|
| 去背景 | iLoveAPI `removebackgroundimage` | `api.ilovepdf.com` | [remove-bg-guide.md](./remove-bg-guide.md) |
| 视觉识别 | 智谱 `glm-4.6v-flash`（免费） | `open.bigmodel.cn/api/paas/v4` | [vision-guide.md](./vision-guide.md) |
| 搭配推荐 | 智谱 `glm-4.7-flash`（免费） | `open.bigmodel.cn/api/paas/v4` | [recommend-guide.md](./recommend-guide.md) |
| 每日穿搭推荐 | 智谱 `glm-4.7-flash`（免费） | `open.bigmodel.cn/api/paas/v4` | [recommend-guide.md](./recommend-guide.md) |

### 4.3 接口定义

```typescript
// ai/remove-bg.ts — 详见 remove-bg-guide.md
interface RemoveBgService {
  removeBackground(imageBuffer: Buffer): Promise<Buffer>;
}

// ai/vision.ts — 详见 vision-guide.md
interface VisionService {
  classify(imageBuffer: Buffer): Promise<ClassifyResult>;
}

// ai/recommend.ts — 详见 recommend-guide.md
interface RecommendService {
  suggestOutfit(params: RecommendParams): Promise<OutfitSuggestion[]>;
  suggestDailyOutfit(params: DailyRecommendParams): Promise<OutfitSuggestion[]>;
}
```

### 4.4 并行调用策略

衣物录入时，去背景和视觉识别并行执行（Promise.all），均使用原图：

```typescript
const [bgResult, classifyResult] = await Promise.all([
  removeBackground(imageBuffer),
  classifyImage(imageBuffer),
]);
```

### 4.5 错误处理与降级

| 场景 | 处理 |
|------|------|
| 去背景失败 | 降级使用原图，提示用户 |
| 视觉识别失败 | 提示用户手动填写所有属性 |
| 视觉识别返回非法枚举 | 丢弃非法值，用户手动补填 |
| GLM 推荐失败 | 提示"推荐服务暂时不可用" |
| GLM 推荐超时（>10s） | 取消请求，提示用户重试 |
| 单用户日调用超限 | 提示"今日 AI 使用次数已达上限" |

### 4.6 成本控制

- 每次录入：1 次去背景（iLoveAPI）+ 1 次视觉识别（智谱）= 2 次 API 调用
- 每次推荐：1 次 GLM 调用
- 限制：单用户每日 AI 调用上限（可配置，建议初始值：录入 20 次 + 推荐 10 次）
- 监控：记录每日 API 调用次数

---

## 5. 图片存储方案

### 5.1 R2 存储结构

```
closet-bucket/
  {userId}/
    {itemId}/
      original.jpg          # 原图
      thumbnail.jpg         # 缩略图（宽 400px，质量 80%）
      bg-removed.png        # 去背景图（透明 PNG）
```

### 5.2 上传流程

```
客户端拍照 → 压缩到 2MB 以内
→ 直传 R2（预签名 URL）       ← 减少 Vercel Serverless 流量
→ 返回图片 URL
→ 服务端触发去背景 + 生成缩略图
→ 保存衣物记录（含 imageUrl、thumbnailUrl）
```

**直传 R2 的理由：** Vercel Serverless 有请求体大小限制（4.5MB），且图片经过 Server 会消耗 Serverless 计算时间。客户端直传 R2 更高效。

### 5.3 预签名 URL 流程

```
1. 客户端请求上传 URL
2. 服务端生成 R2 预签名 PUT URL（有效期 5 分钟）
3. 客户端直传图片到 R2
4. 客户端确认上传完成，通知服务端
5. 服务端并行处理：去背景 + 视觉识别（Promise.all，用原图）
6. 服务端生成缩略图（Sharp）
7. 返回衣物记录
```

### 5.4 缩略图生成

- 服务端使用 Sharp 库生成
- 规格：宽 400px，等比缩放，质量 80%，JPEG 格式
- 原图和缩略图同时存储

### 5.5 图片访问策略

R2 使用私有桶，按文件类型区分访问方式：

| 文件类型 | 访问方式 | 理由 |
|---------|---------|------|
| 缩略图（thumbnail.jpg） | 公开访问（R2 自定义域名 + 公开前缀路径） | 高频访问，信息量低，隐私风险可控 |
| 原图（original.jpg） | 预签名 URL（有效期 1 小时） | 隐私数据，按需访问 |
| 去背景图（bg-removed.png） | 预签名 URL（有效期 1 小时） | 隐私数据 |

**存储结构调整：**
```
closet-bucket/
  public/                      # 公开目录（缩略图）
    {userId}/
      {itemId}/
        thumbnail.jpg
  private/                     # 私有目录（原图、去背景图）
    {userId}/
      {itemId}/
        original.jpg
        bg-removed.png
```

**访问逻辑：**
- 列表页/卡片展示：使用缩略图公开 URL，无需签名
- 查看大图/编辑页面：服务端按需生成原图签名 URL
- 图片 URL（缩略图公开 URL）持久化在数据库中，删除衣物时异步清理 R2 文件

---

## 6. 认证方案

### 6.1 流程

```
用户输入邮箱
→ 服务端通过 Resend 发送验证码邮件
→ 服务端存储验证码（Redis / 内存，有效期 5 分钟）
→ 用户输入验证码
→ 服务端校验验证码
→ 生成 JWT（有效期 7 天）
→ 返回 Token → 客户端存储（httpOnly cookie 或 localStorage）
```

### 6.2 验证码规则

| 规则 | 值 |
|------|-----|
| 有效期 | 5 分钟 |
| 发送间隔 | 60 秒 |
| 格式 | 6 位数字 |
| 每日上限 | 同一邮箱 10 次/天 |

### 6.3 JWT 策略

- 存储方式：httpOnly + secure + sameSite=Strict cookie（防 XSS + 防 CSRF）
- 有效期：7 天
- Payload：`{ userId, email }`
- 中间件校验：`middleware.ts` 拦截 `(app)` 路由组，未登录重定向到 `/login`

### 6.4 V1 简化处理

- 验证码存储：Vercel KV（Serverless 兼容，支持 TTL），VPS 阶段迁移到 Redis
- 不做 Token 刷新机制（7 天过期后重新登录）
- 不做多端登录控制
- iOS PWA cookie 兼容性需真机验证

---

## 7. 界面层方案

### 7.1 导航模型

底部 Tab 导航（移动端标准模式），4 个主 Tab：

| Tab | 图标 | 页面 | 说明 |
|-----|------|------|------|
| 衣柜 | 👔 | `/closet` | 衣物列表，核心入口 |
| 搭配 | 👗 | `/outfits` | 搭配模板列表 |
| 日历 | 📅 | `/calendar` | 穿搭日历 + 今日穿搭 |
| 我的 | 👤 | `/settings` | 成员管理、设置 |

**设计原则：**
- 4 个 Tab 不超过 5 个，拇指可达
- "添加衣物"作为浮动按钮（FAB）放在衣柜页面右下角
- "今日穿搭推荐"从日历页或衣柜页进入，不占 Tab 位

### 7.2 页面结构与交互

#### 衣柜页（/closet）

```
┌──────────────────────────┐
│  成员切换栏（横向滚动）     │
│  [我] [宝宝] [妈妈]       │
├──────────────────────────┤
│  筛选栏（可展开/收起）      │
│  季节 | 大类 | 颜色        │
├──────────────────────────┤
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐   │
│  │  │ │  │ │  │ │  │   │
│  │衣│ │衣│ │衣│ │衣│   │
│  │物│ │物│ │物│ │物│   │
│  │1 │ │2 │ │3 │ │4 │   │
│  └──┘ └──┘ └──┘ └──┘   │
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐   │
│  │  │ │  │ │  │ │  │   │
│  └──┘ └──┘ └──┘ └──┘   │
│                     [+FAB]│
└──────────────────────────┘
```

- **展示模式**：网格视图（默认，3 列缩略图）/ 列表视图（可切换）
- **筛选**：点击筛选栏展开筛选面板，支持组合筛选
- **点击衣物**：进入详情页（/item/[id]），可编辑/删除
- **FAB 按钮**：打开相机拍照或从相册选择

#### 添加衣物页（/add）

```
┌──────────────────────────┐
│  步骤指示器 ①拍照 ②确认 ③保存 │
├──────────────────────────┤
│                          │
│    ┌──────────────┐      │
│    │              │      │
│    │  图片预览区   │      │
│    │  （去背景后） │      │
│    │              │      │
│    └──────────────┘      │
│                          │
│  大类：[上装 ▼]           │
│  子类：[衬衫 ▼]           │
│  颜色：[🔵 蓝色]         │
│  季节：☑春 ☐夏 ☑秋 ☐冬   │
│  图案：◉纯色              │
│                          │
│  所属成员：[我 ▼]         │
│  备注：[            ]     │
│                          │
│  [重新识别]    [保存]     │
└──────────────────────────┘
```

- **分步引导**：拍照 → AI 识别结果确认 → 保存
- **AI 结果预填**：所有字段预填 AI 识别结果，用户可修改
- **重新识别**：如果结果不满意，可重新调 AI（消耗额度）
- **去背景中**：显示 loading 状态，支持取消

#### 搭配模板页（/outfits）

```
┌──────────────────────────┐
│  搭配模板                  │
│  [全部] [休闲] [商务] [运动] │
├──────────────────────────┤
│  ┌────────────────────┐  │
│  │  ┌──┐ ┌──┐ ┌──┐   │  │
│  │  │上│ │下│ │鞋│   │  │
│  │  └──┘ └──┘ └──┘   │  │
│  │  春日休闲  手动创建  │  │
│  └────────────────────┘  │
│  ┌────────────────────┐  │
│  │  ┌──┐ ┌──┐ ┌──┐   │  │
│  │  │上│ │下│ │外套│  │  │
│  │  └──┘ └──┘ └──┘   │  │
│  │  商务简约  AI 推荐   │  │
│  └────────────────────┘  │
│                     [+FAB]│
└──────────────────────────┘
```

- **筛选**：按场景（Occasion）筛选
- **展示**：卡片视图，展示搭配中的衣物缩略图
- **点击**：进入搭配详情，可编辑
- **FAB**：新建搭配（手动）或请求 AI 推荐

#### 搭配创建页（/outfit/new）

```
┌──────────────────────────┐
│  创建搭配                  │
│  场景：◉休闲              │
├──────────────────────────┤
│  上装位                    │
│  ┌──┐ ┌──┐ ┌──┐         │
│  │  │ │  │ │ + │         │
│  └──┘ └──┘ └──┘         │
│  下装位                    │
│  ┌──┐ ┌──┐ ┌──┐         │
│  │  │ │  │ │ + │         │
│  └──┘ └──┘ └──┘         │
│  鞋靴位                    │
│  ┌──┐ ┌──┐ ┌──┐         │
│  │  │ │  │ │ + │         │
│  └──┘ └──┘ └──┘         │
│  外套位（可选）             │
│  ┌──┐ ┌──┐ ┌──┐         │
│  │  │ │  │ │ + │         │
│  └──┘ └──┘ └──┘         │
│  配饰位（可选，最多3件）     │
│  ┌──┐ ┌──┐ ┌──┐         │
│  │  │ │  │ │ + │         │
│  └──┘ └──┘ └──┘         │
│                          │
│  [AI推荐]       [保存模板] │
└──────────────────────────┘
```

- **分区展示**：按 slot（位）分区，每个 slot 最多对应数量限制的衣物
- **选择衣物**：点击"+"打开衣物选择器（按当前成员过滤）
- **AI 推荐**：一键调用 AI，返回推荐方案，用户确认后填充

#### 穿搭日历页（/calendar）

```
┌──────────────────────────┐
│  ◁ 2026年3月 ▷           │
├──────────────────────────┤
│  一 二 三 四 五 六 日      │
│  .. .. .. .. .. 1  2     │
│  3  4  5  6  7  8  9     │
│  👔10 11 12 👔13 14 15   │
│  16 17 👔18 19 20 21 22  │
│  23 24 25 26 27 28 29    │
│  30 31                   │
├──────────────────────────┤
│  3月10日 穿搭              │
│  ┌──┐ ┌──┐ ┌──┐         │
│  │上│ │下│ │鞋│         │
│  └──┘ └──┘ └──┘         │
│                          │
│  [记录今日穿搭]            │
└──────────────────────────┘
```

- **日历视图**：月视图，有穿搭记录的日期显示衣物图标
- **日期切换**：点击日期显示当日穿搭详情
- **今日高亮**：当天日期高亮显示
- **底部入口**："记录今日穿搭"按钮

#### 今日穿搭/推荐页（/today）

```
┌──────────────────────────┐
│  今日穿搭                  │
│  🌤 18°C 晴              │
├──────────────────────────┤
│  AI 推荐方案               │
│  ┌────────────────────┐  │
│  │  方案一：春日休闲    │  │
│  │  ┌──┐ ┌──┐ ┌──┐   │  │
│  │  │上│ │下│ │鞋│   │  │
│  │  └──┘ └──┘ └──┘   │  │
│  │  "蓝色衬衫搭配..."    │  │
│  │       [采用此方案]    │  │
│  └────────────────────┘  │
│  ┌────────────────────┐  │
│  │  方案二：轻商务      │  │
│  │  ┌──┐ ┌──┐ ┌──┐   │  │
│  │  │上│ │下│ │鞋│   │  │
│  │  └──┘ └──┘ └──┘   │  │
│  │       [采用此方案]    │  │
│  └────────────────────┘  │
│                          │
│  [手动选择穿搭]            │
└──────────────────────────┘
```

- **天气展示**：顶部显示当日天气（温度 + 天气状况）
- **AI 推荐**：展示 2-3 个推荐方案，每个方案有"采用"按钮
- **采用后**：自动保存为穿搭记录（快照）
- **手动选择**：跳转到搭配创建页

### 7.3 UI 设计原则

| 原则 | 说明 |
|------|------|
| 移动优先 | 所有页面先按 375px 宽度设计，平板/桌面端适配 |
| 底部导航 | 4 Tab，拇指可达区域 |
| FAB 操作 | 主要创建操作用浮动按钮（添加衣物、创建搭配） |
| 卡片式布局 | 搭配、穿搭记录用卡片展示，衣物用网格/列表 |
| 图片优先 | 衣物和搭配的展示以缩略图为核心，减少文字阅读负担 |
| 操作反馈 | AI 识别中/去背景中等异步操作必须有 loading 状态 |
| 确认防误删 | 删除操作必须有二次确认弹窗 |
| 空状态引导 | 衣物为空、搭配为空时显示引导操作 |

### 7.4 交互细节

| 场景 | 交互 |
|------|------|
| 拍照上传 | 相机 + 相册双入口，相机优先 |
| 筛选 | 筛选栏点击展开筛选面板（底部 sheet），支持重置 |
| 成员切换 | 衣柜页顶部横向滚动 Tab，全局生效 |
| 搭配选衣 | 从当前成员的衣物库中选择，支持按分类筛选 |
| AI 识别 loading | 全屏/区域 loading + 进度文字（"正在识别颜色..."） |
| 图片查看 | 点击衣物大图查看，支持缩放 |
| 下拉刷新 | 衣柜页、搭配列表页支持下拉刷新 |
| 无限滚动 | 衣物列表分页加载，滚动到底部自动加载下一页 |

### 7.5 技术选型

| 项 | 选型 | 理由 |
|----|------|------|
| CSS 框架 | Tailwind CSS | Next.js 生态标配，移动端友好 |
| 组件库 | 不用第三方 UI 库 | C 端应用需要自定义设计，第三方库风格不匹配 |
| 状态管理 | React 内置（useState/useReducer） | V1 复杂度不高，不需要 Redux/Zustand |
| 表单 | React Hook Form + Zod | 类型安全，性能好 |
| 动画 | Tailwind + CSS transitions | 简单过渡即可，不需要 Framer Motion |
| 图标 | Lucide React | 轻量，风格一致 |
| 图片处理 | next/image | Next.js 原生优化 |

---

## 8. PWA 方案

### 8.1 PWA 配置

- **manifest.json**：应用名、图标、主题色、启动画面
- **Service Worker**：使用 next-pwa 或 @serwist/next
- **安装提示**：监听 `beforeinstallprompt`，展示自定义安装引导

### 8.2 缓存策略

| 资源类型 | 策略 | 说明 |
|---------|------|------|
| App Shell（HTML/CSS/JS） | Cache First | 首次加载后缓存，后续离线可用 |
| 图片 | Stale While Revalidate | 优先用缓存，后台更新 |
| API 数据 | Network First | 优先请求网络，失败用缓存 |
| 静态资源（字体/图标） | Cache First | 永久缓存，版本更新时清理 |

### 8.3 离线能力

- **可用离线**：浏览已缓存的衣物列表、查看已缓存的搭配、查看穿搭日历（已缓存数据）
- **不可离线**：添加衣物（需要 AI）、AI 推荐、保存穿搭记录
- **离线提示**：网络断开时顶部显示提示条

---

## 9. 部署方案

### 9.1 Vercel 阶段

| 项 | 配置 |
|----|------|
| 框架 | Next.js |
| 数据库 | Vercel Postgres (Neon) |
| 存储 | Cloudflare R2 |
| 邮件 | Resend（免费额度 3000 封/月） |
| 去背景 | iLoveAPI `removebackgroundimage` |
| AI 视觉识别 | 智谱 `glm-4.6v-flash`（免费） |
| AI 搭配推荐 | 智谱 `glm-4.7-flash`（免费） |
| 天气 | Open-Meteo |
| 域名 | 自定义域名（可选） |
| 环境变量 | Vercel 环境变量管理 |

### 9.2 VPS 迁移路径

| 组件 | Vercel → VPS |
|------|-------------|
| Next.js | PM2 部署 / Docker |
| PostgreSQL | Vercel Postgres → 自建 PG |
| R2 | 不变（继续用 R2） |
| 去背景 | 不变（iLoveAPI REST API） |
| 邮件 | 不变（Resend） |
| AI | 不变 |
| 数据迁移 | `pg_dump` + `pg_restore` |

### 9.3 环境变量清单

```env
# Database
DATABASE_URL=

# Auth
JWT_SECRET=
RESEND_API_KEY=                      # Resend API Key

# Storage
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=
R2_PUBLIC_URL=

# AI Services
ILOVE_PUBLIC_KEY=                  # iLoveAPI 公钥（详见 remove-bg-guide.md）
ILOVE_SECRET_KEY=                  # iLoveAPI 密钥
ILOVE_REGION=eu                    # iLoveAPI 地域
ZHIPU_VISION_API_KEY=              # 智谱视觉识别（详见 vision-guide.md）
ZHIPU_GLM_API_KEY=                 # 智谱搭配推荐（详见 recommend-guide.md）

# Weather (无需 Key，但可配置城市)
OPEN_METEO_API_URL=
```
