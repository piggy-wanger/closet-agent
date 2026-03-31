# 电子衣柜（Magic Closet）— 形式化规范

> 版本：V1.1  
> 日期：2026-03-31  
> 状态：已定稿

---

## 目录

1. [术语定义](#1-术语定义)
2. [分类体系](#2-分类体系)
3. [颜色体系](#3-颜色体系)
4. [属性标签体系](#4-属性标签体系)
5. [数据模型](#5-数据模型)
6. [业务流程规范](#6-业务流程规范)
7. [AI 能力规范](#7-ai-能力规范)
8. [搭配与穿搭规范](#8-搭配与穿搭规范)
9. [用户与权限规范](#9-用户与权限规范)
10. [技术约束](#10-技术约束)
11. [非功能性需求](#11-非功能性需求)
12. [风险与对策](#12-风险与对策)
13. [验证标准](#13-验证标准)

---

## 1. 术语定义

| 术语 | 定义 |
|------|------|
| 衣物（ClothingItem） | 用户录入的一件衣物，含图片、分类、颜色等属性 |
| 成员（Member） | 一个账号下的家庭成员，用于数据筛选维度，不需要独立账号 |
| 搭配模板（OutfitTemplate） | 用户手动或 AI 推荐生成的衣物组合方案，可复用 |
| 穿搭记录（OutfitLog） | 用户某天实际穿着的记录，保存时为搭配的快照 |
| 大类（Category） | 衣物的一级分类，枚举，必填 |
| 子类（SubCategory） | 衣物的二级分类，枚举，可选（nullable） |
| 主色（PrimaryColor） | 衣物的主要颜色，从预定义色卡中选一个，必填 |
| 属性标签（Tag） | 衣物的季节（多选，衣物标签）和图案（单选，衣物标签），搭配模板的场景（单选，搭配标签） |

---

## 2. 分类体系

### 2.1 设计原则

- 两级分类：大类（必填）+ 子类（可选）
- 枚举模式：只能从预设列表选择，不允许自由输入
- 大类与子类分别存储，子类 nullable

### 2.2 大类（Category）— 枚举，必填

| 枚举值 | 中文名 | 说明 |
|--------|--------|------|
| `UPPER` | 上装 | 覆盖上半身的基础层衣物 |
| `LOWER` | 下装 | 裤、裙 |
| `UNDERWEAR` | 贴身衣物 | 内衣、内裤、袜子等贴身衣物 |
| `SHOES` | 鞋靴 | 各类鞋 |
| `OUTERWEAR` | 外套 | 可独立穿在最外层的衣物（夹克、大衣等） |
| `ACCESSORY` | 配饰 | 帽、包、围巾、腰带、墨镜、首饰等 |

**大类边界规则：** 有拉链/扣子可独立穿在最外层的 → `OUTERWEAR`；否则 → `UPPER`。不确定时默认归 `UPPER`。

**分开的理由：** 外套是穿搭中的叠加层（可选、受天气影响），上装是基础层（几乎必选）。两者在搭配逻辑和筛选场景中角色不同。

### 2.3 子类（SubCategory）— 枚举，可选（nullable）

| 所属大类 | 枚举值 | 中文名 |
|----------|--------|--------|
| UPPER | TSHIRT | T恤 |
| UPPER | SHIRT | 衬衫 |
| UPPER | BLOUSE | 女士衬衫 |
| UPPER | SWEATSHIRT | 卫衣 |
| UPPER | HOODIE | 带帽卫衣 |
| UPPER | SWEATER | 毛衣 |
| UPPER | TANK | 背心 |
| UPPER | POLO | POLO衫 |
| LOWER | TROUSERS | 长裤 |
| LOWER | WIDE_PANTS | 阔腿裤 |
| LOWER | SHORTS | 短裤 |
| LOWER | LEGGINGS | 打底裤/瑜伽裤 |
| LOWER | SKIRT | 半身裙 |
| LOWER | DRESS | 连衣裙 |
| UNDERWEAR | BRA | 内衣 |
| UNDERWEAR | UNDERPANTS | 内裤 |
| UNDERWEAR | SOCKS | 袜子 |
| UNDERWEAR | STOCKINGS | 丝袜/连裤袜 |
| SHOES | SNEAKERS | 运动鞋 |
| SHOES | LEATHER | 皮鞋 |
| SHOES | HEELS | 高跟鞋 |
| SHOES | FLATS | 平底鞋 |
| SHOES | SANDALS | 凉鞋 |
| SHOES | BOOTS | 靴子 |
| OUTERWEAR | JACKET | 夹克 |
| OUTERWEAR | COAT | 风衣 |
| OUTERWEAR | DOWN | 羽绒服 |
| OUTERWEAR | PUFFER | 棉服/面包服 |
| OUTERWEAR | BLAZER | 西装外套 |
| OUTERWEAR | CARDIGAN | 开衫 |
| ACCESSORY | HAT | 帽子 |
| ACCESSORY | SCARF | 围巾 |
| ACCESSORY | BAG | 包包 |
| ACCESSORY | BELT | 腰带 |
| ACCESSORY | SUNGLASSES | 墨镜 |
| ACCESSORY | EARRINGS | 耳夹/耳环 |
| ACCESSORY | NECKLACE | 项链 |
| ACCESSORY | RING | 戒指 |
| ACCESSORY | HAIR_ACCESSORY | 发饰 |

**子类规则：**
- AI 识别时尽量填，允许为空
- 用户可随时手动补充或修正
- 子类为空不影响核心流程，只影响筛选精度

---

## 3. 颜色体系

### 3.1 设计原则

- 预定义色卡，20 色
- 每件衣服选 1 个主色（单选，必填）
- 枚举模式：只能从色卡选择，不允许自由输入

### 3.2 色卡定义

#### 基础色（14）

| 枚举值 | 中文名 | 覆盖范围 |
|--------|--------|---------|
| `WHITE` | 白色 | 米白、奶白、象牙白 |
| `BLACK` | 黑色 | 纯黑、碳灰偏黑 |
| `LIGHT_GRAY` | 浅灰 | 浅灰、银灰 |
| `DARK_GRAY` | 深灰 | 中灰、深灰、炭灰 |
| `RED` | 红色 | 正红、砖红 |
| `BLUE` | 蓝色 | 浅蓝、天蓝、宝蓝 |
| `NAVY` | 藏蓝 | 海军蓝、深蓝偏黑 |
| `GREEN` | 绿色 | 草绿、翠绿、薄荷绿 |
| `ARMY_GREEN` | 军绿 | 墨绿、橄榄绿、卡其绿 |
| `YELLOW` | 黄色 | 明黄 |
| `ORANGE` | 橙色 | 橘色、焦糖色 |
| `PURPLE` | 紫色 | 淡紫、深紫、薰衣草 |
| `PINK` | 粉色 | 粉红、裸粉、腮红粉 |
| `BROWN` | 棕色 | 深棕、咖啡 |

#### 中性/特殊色（6）

| 枚举值 | 中文名 | 覆盖范围 |
|--------|--------|---------|
| `BEIGE` | 米色 | 米色、燕麦色、杏色 |
| `KHAKI` | 卡其 | 驼色、浅卡其、奶茶色 |
| `BURGUNDY` | 酒红 | 酒红、暗红 |
| `PALE_YELLOW` | 鹅黄 | 柔和的浅黄 |
| `PATTERNED` | 花色 | 有印花/花纹的衣物，不细分底色 |
| `MULTI` | 多色 | 拼色、撞色，无法归入单一颜色 |

### 3.3 颜色判定规则

- 衣服有明显两种颜色各占一半 → 归为 `MULTI`
- 衣服有花纹但底色明显 → 归为 `PATTERNED`
- 颜色处于两色边界时 → 根据色温倾向归入最近色卡项
- AI 识别后用户确认/修正

---

## 4. 属性标签体系

### 4.1 设计原则

- 枚举多选：只能从预设列表勾选，不允许自由输入
- 每个标签维度独立，用户可多选
- AI 识别时尽量填充，用户可手动补充

### 4.2 标签维度

#### 季节（Season）— 多选（衣物标签）

| 枚举值 | 中文名 |
|--------|--------|
| `SPRING` | 春 |
| `SUMMER` | 夏 |
| `AUTUMN` | 秋 |
| `WINTER` | 冬 |

**规则：** 一件衣服可以同时标记多个季节。例如：`SPRING` + `AUTUMN` 表示春秋两季均可穿。

#### 场景（Occasion）— 单选（搭配标签，挂在搭配模板上，不在单件衣物上）

| 枚举值 | 中文名 |
|--------|--------|
| `CASUAL` | 休闲 |
| `BUSINESS` | 商务 |
| `SPORT` | 运动 |
| `FORMAL` | 正式 |
| `HOME` | 居家 |

**规则：** 场景是搭配组合的属性，不是单件衣物的属性。一件 T 恤 本身没有"商务"或"休闲"的标签，是搭配成套之后才有场景定位。场景之间互斥，不可多选。

#### 图案（Pattern）— 单选（衣物标签）

| 枚举值 | 中文名 |
|--------|--------|
| `SOLID` | 纯色 |
| `STRIPED` | 条纹 |
| `PLAID` | 格子 |
| `PRINTED` | 印花 |

**规则：** 一件衣服只归属一个主要图案类型。图案之间互斥，不可多选。

### 4.3 V1 不做的标签

- 材质（棉、丝绸、牛仔等）— V2 考虑

---

## 5. 数据模型

### 5.1 User（用户）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | String | PK | 用户 ID |
| phone | String | UNIQUE, NOT NULL | 手机号（脱敏存储） |
| createdAt | DateTime | NOT NULL | 注册时间 |
| updatedAt | DateTime | NOT NULL | 更新时间 |

**注册规则：**
- 创建用户时自动创建一个默认成员，名称默认为"我"，用户可改名
- 默认成员与用户生命周期绑定，不可删除（可改名）

### 5.2 Member（家庭成员）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | String | PK | 成员 ID |
| userId | String | FK → User, NOT NULL | 所属用户 |
| name | String | NOT NULL | 成员名称 |
| avatar | String? | nullable | 头像 URL |
| createdAt | DateTime | NOT NULL | 创建时间 |
| updatedAt | DateTime | NOT NULL | 更新时间 |

**规则：**
- 一个用户下可创建多个成员
- 成员之间数据隔离，V1 不支持跨成员共享

### 5.3 ClothingItem（衣物）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | String | PK | 衣物 ID |
| userId | String | FK → User, NOT NULL | 所属用户 |
| memberId | String | FK → Member, NOT NULL | 所属成员 |
| category | Enum(Category) | NOT NULL | 大类（见 2.2） |
| subCategory | Enum(SubCategory)? | nullable | 子类（见 2.3） |
| primaryColor | Enum(Color) | NOT NULL | 主色（见 3.2） |
| seasons | Enum(Season)[] | NOT NULL, array | 季节标签，多选 |
| patterns | Enum(Pattern) | NOT NULL | 图案标签，单选 |
| imageUrl | String | NOT NULL | R2 原图 URL |
| thumbnailUrl | String | NOT NULL | R2 缩略图 URL |
| brand | String? | nullable | 品牌 |
| note | String? | nullable | 备注 |
| createdAt | DateTime | NOT NULL | 创建时间 |
| updatedAt | DateTime | NOT NULL | 更新时间 |

### 5.4 OutfitTemplate（搭配模板）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | String | PK | 模板 ID |
| userId | String | FK → User, NOT NULL | 所属用户 |
| memberId | String | FK → Member, NOT NULL | 所属成员 |
| name | String? | nullable | 模板名称 |
| items | OutfitTemplateItem[] | NOT NULL | 搭配项列表 |
| occasion | Enum(Occasion) | NOT NULL | 穿搭场景，单选 |
| source | Enum | NOT NULL | 来源：MANUAL / AI |
| createdAt | DateTime | NOT NULL | 创建时间 |
| updatedAt | DateTime | NOT NULL | 更新时间 |

### 5.5 OutfitTemplateItem（搭配项）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | String | PK | 搭配项 ID |
| templateId | String | FK → OutfitTemplate, NOT NULL | 所属模板 |
| clothingItemId | String | FK → ClothingItem, NOT NULL | 关联衣物 |
| slot | Enum(Category) | NOT NULL | 所占位（UPPER/LOWER/SHOES/OUTERWEAR/ACCESSORY） |

**搭配数量限制：**

| 位（slot） | 最大数量 | 说明 |
|-------------|---------|------|
| UPPER | 1 | 上装最多 1 件 |
| LOWER | 1 | 下装最多 1 件 |
| SHOES | 1 | 鞋靴最多 1 件 |
| OUTERWEAR | 1 | 外套最多 1 件 |
| ACCESSORY | 3 | 配饰最多 3 件 |

### 5.6 OutfitLog（穿搭记录）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | String | PK | 记录 ID |
| userId | String | FK → User, NOT NULL | 所属用户 |
| memberId | String | FK → Member, NOT NULL | 所属成员 |
| date | Date | NOT NULL, UNIQUE(userId, memberId, date) | 穿搭日期 |
| items | OutfitLogItem[] | NOT NULL | 穿搭项列表（快照） |
| source | Enum | NOT NULL | 来源：MANUAL / AI / TEMPLATE |
| templateId | String? | nullable, FK → OutfitTemplate | 关联模板（如有） |
| weatherInfo | Json? | nullable | 当日天气快照 |
| note | String? | nullable | 备注 |
| createdAt | DateTime | NOT NULL | 创建时间 |

### 5.7 OutfitLogItem（穿搭快照项）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | String | PK | 快照项 ID |
| outfitLogId | String | FK → OutfitLog, NOT NULL | 所属记录 |
| clothingItemId | String | FK → ClothingItem, NOT NULL | 关联衣物 |
| thumbnailUrl | String | NOT NULL | 衣物缩略图快照 |
| name | String | NOT NULL | 衣物描述快照 |
| category | Enum(Category) | NOT NULL | 分类快照 |
| slot | Enum(Category) | NOT NULL | 所占位 |
| color | Enum(Color) | NOT NULL | 颜色快照 |

**快照规则：**
- 穿搭记录保存时，复制当时搭配中每件衣物的关键信息作为快照
- 后续衣物修改、模板删除、模板编辑均不影响已保存的穿搭记录
- `templateId` 仅作为溯源引用，不建立数据依赖

---

## 6. 业务流程规范

### 6.1 用户注册登录

```
用户输入手机号 → 请求发送验证码（腾讯云短信）
→ 用户输入验证码 → 服务端校验 → 生成/查找用户
→ 返回 JWT Token → 客户端存储
```

**规则：**
- 登录方式：手机号 + 验证码
- 验证码有效期：5 分钟
- 同一手机号 60 秒内不可重复发送
- Token 有效期：7 天

### 6.2 衣物录入流程

```
用户拍照 → 上传图片至 R2（原图+生成缩略图）
→ 调用去背景 API（Remove.bg / Rembg）
→ 调用 AI 视觉识别 API（智谱 MCP）
  → 返回：大类、子类、主色、季节、场景、图案
→ 展示识别结果给用户
→ 用户确认或手动修正
→ 保存衣物记录
```

**规则：**
- 大类和主色：用户必须确认，不允许跳过
- 子类：AI 识别结果预填，用户可改可留空
- 标签（季节/场景/图案）：AI 识别结果预填，用户可改
- 去背景失败时：允许使用原图保存，提示用户可后续重试

### 6.3 衣物管理

```
列表展示 → 按成员/季节/大类/子类/颜色/标签筛选
→ 编辑（修改分类/颜色/标签等）→ 删除（软删除）
```

**规则：**
- 默认按创建时间倒序
- 删除衣物时：检查是否被搭配模板引用，如被引用则提示用户确认
- 筛选支持组合条件（成员 + 季节 + 大类 等）

### 6.4 手动搭配流程

```
用户选择成员 → 从衣物列表中挑选衣物组合
→ 按位（上装/下装/鞋/外套/配饰）排列
→ 可选：命名模板
→ 保存为搭配模板
```

**规则：**
- 至少包含 1 件衣物才能保存
- 遵守搭配数量限制（见 5.5）
- 衣物必须属于同一成员

### 6.5 AI 推荐搭配流程

```
用户选择成员 → 可选：指定季节/场景偏好
→ 服务端调用 GLM API，传入成员衣物数据
→ AI 返回推荐搭配方案（可能多个）
→ 用户选择/调整 → 保存为搭配模板或直接记录穿搭
```

**规则：**
- AI 推荐的每件衣物必须来自该成员的实际衣物库
- AI 推荐结果用户必须确认后才能保存
- 推荐时考虑季节匹配、颜色协调、场景适配

### 6.6 每日穿搭推荐流程

```
用户打开每日推荐（或服务端定时推送建议）
→ 获取用户当日位置天气（Open-Meteo）
→ 结合成员历史穿搭记录 + 衣物库
→ 调用 GLM API 生成推荐方案
→ 用户确认/调整 → 保存为穿搭记录
```

**规则：**
- 天气数据来源：Open-Meteo（免费，无需 Key）
- 用户需授权位置或手动设置城市
- 推荐结果仅供参考，用户必须主动确认

### 6.7 每日穿搭记录流程

```
用户选择日期 + 成员
→ 可从搭配模板一键引用 / 手动选衣 / 从 AI 推荐中选取
→ 确认穿搭内容
→ 保存穿搭记录（快照模式）
```

**规则：**
- 每个成员每天只能有一条穿搭记录（覆盖更新）
- 保存时生成快照，与模板解耦
- 可查看历史穿搭日历视图

---

## 7. AI 能力规范

### 7.1 AI 调用清单

| 能力 | 服务商 | 用途 | 调用时机 |
|------|--------|------|---------|
| 去背景 | Remove.bg / Rembg | 衣物照片去背景 | 录入时 |
| 分类+颜色+标签识别 | 智谱 MCP | 识别衣物属性 | 录入时 |
| 搭配推荐 | 智谱 GLM | 生成搭配方案 | 用户请求时 |
| 每日穿搭推荐 | 智谱 GLM | 基于天气+历史推荐 | 用户请求时 |

### 7.2 AI 识别输出规范

AI 视觉识别 API 的输出必须映射到本规范定义的枚举值：

```
输入：去背景后的衣物图片
输出（JSON）：
{
  "category": "UPPER",          // 必须是 2.2 定义的枚举值
  "subCategory": "SHIRT",       // 必须是 2.3 定义的枚举值，可为 null
  "primaryColor": "BLUE",       // 必须是 3.2 定义的枚举值
  "seasons": ["SPRING", "AUTUMN"],  // 必须是 4.2 定义的枚举值
  "occasions": ["CASUAL"],      // 必须是 4.2 定义的枚举值
  "patterns": ["SOLID"]         // 必须是 4.2 定义的枚举值
}
```

**关键规则：**
- AI 输出必须在 prompt 中约束为预定义枚举值
- 如果 AI 返回不在枚举范围内的值，服务端应做映射或丢弃并要求重新识别
- AI 的不确定性由用户确认环节兜底

### 7.3 AI 搭配推荐输入规范

调用 GLM 进行搭配推荐时，传入结构化数据：

```
输入：
{
  "member": { "name": "...", "gender": "..." },
  "wardrobe": [
    { "id": "...", "category": "UPPER", "subCategory": "SHIRT", "primaryColor": "BLUE", "seasons": [...], "occasions": [...] },
    ...
  ],
  "preference": { "season": "SPRING", "occasion": "CASUAL" },  // 可选
  "weather": { "temp": 18, "condition": "sunny" }               // 每日推荐时有
}

输出：
{
  "suggestions": [
    {
      "name": "春日休闲",
      "items": ["clothing_item_id_1", "clothing_item_id_2", ...],
      "reason": "蓝色衬衫搭配卡其长裤，适合春季休闲场景..."
    },
    ...
  ]
}
```

**关键规则：**
- 推荐的衣物 ID 必须存在于该成员的衣物库中，服务端校验
- 每个推荐方案需遵守搭配数量限制（见 5.5）
- 返回推荐理由，帮助用户理解 AI 的搭配逻辑

---

## 8. 搭配与穿搭规范

### 8.1 搭配模板规则

| 规则 | 说明 |
|------|------|
| 成员归属 | 搭配模板归属于创建它的成员，V1 不支持跨成员共享 |
| 衣物来源 | 模板中的衣物必须属于同一成员 |
| 数量限制 | 上装/下装/鞋靴/外套各最多 1 件，配饰最多 3 件 |
| 最小数量 | 至少 1 件衣物 |
| 来源标记 | 标记来源为 MANUAL（手动）或 AI（AI 推荐） |
| 删除影响 | 删除模板不影响已引用该模板的穿搭记录（快照解耦） |

### 8.2 穿搭记录规则

| 规则 | 说明 |
|------|------|
| 快照模式 | 保存时复制衣物关键信息，后续变更不影响历史记录 |
| 唯一约束 | 每个成员每天最多一条穿搭记录 |
| 更新方式 | 同一天重复记录为覆盖更新 |
| 模板引用 | 可从搭配模板一键创建，但保存后为独立快照 |
| 天气快照 | 每日穿搭推荐产生的记录附带当日天气信息 |

### 8.3 衣物删除的级联规则

```
用户删除衣物
→ 检查该衣物是否被搭配模板引用
  → 是：提示"该衣物被 N 个搭配模板引用，删除后模板将移除该衣物"
  → 用户确认 → 从模板中移除该衣物（不删除模板本身）
  → 模板衣物数变为 0 时：提示并删除该模板
→ 检查该衣物是否被穿搭快照引用
  → 快照不受影响（已解耦）
→ 执行删除
```

---

## 9. 用户与权限规范

### 9.1 权限模型

V1 采用简单的用户级隔离：

| 操作 | 权限 |
|------|------|
| 管理自己的衣物 | ✅ 创建者本人 |
| 管理自己的搭配模板 | ✅ 创建者本人 |
| 查看自己的穿搭记录 | ✅ 创建者本人 |
| 查看他人的数据 | ❌ V1 不支持 |

### 9.2 成员数据隔离

| 操作 | 规则 |
|------|------|
| 查看某成员的衣物 | ✅ 该成员所属用户 |
| 跨成员共享衣物 | ❌ V1 不支持 |
| 跨成员共享搭配模板 | ❌ V1 不支持 |
| 删除成员 | ✅ 需确认：成员下有衣物时提示影响 |

---

## 10. 技术约束

| 约束项 | 选型 | 说明 |
|--------|------|------|
| 前端框架 | Next.js (App Router) | PWA + SSR |
| 数据库 | PostgreSQL (Prisma ORM) | Vercel Postgres 或 Supabase |
| 图片存储 | Cloudflare R2 | 免费额度：10GB 存储 + 10 万次/月读取 |
| 去背景 | Vercel 阶段 Remove.bg → VPS 阶段 Rembg 自部署 | Remove.bg 50 张/月免费 |
| 视觉识别 | 智谱 MCP 服务 | 分类+颜色+标签识别 |
| 搭配推荐 | 智谱 GLM | 免费/低成本额度 |
| 天气数据 | Open-Meteo | 免费，无需 API Key |
| 短信服务 | 腾讯云短信 | 手机号验证码 |
| 部署 | Vercel（初期）→ VPS（后期） |  |
| PWA | Next.js + Service Worker | 添加到手机桌面 |

---

## 11. 非功能性需求

| 维度 | 要求 |
|------|------|
| 响应速度 | 页面首屏加载 < 2s（3G 网络），API 响应 < 500ms（P95） |
| 图片加载 | 列表页使用缩略图，单张缩略图 < 50KB，原图按需加载 |
| 并发 | V1 预期不高，单实例足够 |
| 数据安全 | 手机号脱敏存储，图片通过签名 URL 访问 |
| 可用性 | Vercel SLA，V1 不做额外高可用 |
| 可维护性 | Prisma 迁移管理 schema，AI 调用封装独立 service 层 |

---

## 12. 风险与对策

| 风险 | 等级 | 对策 |
|------|------|------|
| 图片存储成本随用户增长上升 | 中 | 早期设计图片压缩策略；监控 R2 用量；设置单用户存储上限 |
| AI API 成本不可控 | 中 | 每次录入至少 2 次 API 调用（去背景+识别）；设置单用户日调用上限；监控用量 |
| AI 分类/颜色识别不准确 | 中 | 强制用户确认环节兜底；AI prompt 约束输出为枚举值；收集误识别数据持续优化 prompt |
| Remove.bg 免费额度仅 50 张/月 | 低 | 早期用户量小够用；增长后优先迁移 VPS + Rembg 自部署 |
| PWA 在 iOS 上体验受限 | 中 | 明确告知用户限制；不依赖推送/后台等 iOS PWA 不支持的能力 |
| 智谱 MCP 可用性与成本 | 低 | 封装 AI 调用层，可快速切换服务商 |
| 用户衣物数据量大导致列表加载慢 | 低 | 分页加载 + 缩略图 + 懒加载 |

---

## 13. 验证标准

### 13.1 衣物录入验证

| 验证项 | 预期结果 |
|--------|---------|
| 拍照上传后图片存入 R2 | ✅ 原图 + 缩略图均可访问 |
| 去背景返回透明背景图 | ✅ 背景已去除 |
| AI 识别结果包含大类+主色 | ✅ 必须返回，不允许为空 |
| AI 识别结果映射到枚举值 | ✅ 所有字段均在预定义枚举范围内 |
| 用户可修正 AI 结果并保存 | ✅ 修正后数据正确持久化 |
| 去背景失败时允许原图保存 | ✅ 不阻断录入流程 |

### 13.2 衣物管理验证

| 验证项 | 预期结果 |
|--------|---------|
| 按成员筛选 | ✅ 只显示该成员的衣物 |
| 按大类筛选 | ✅ 正确过滤 |
| 按季节筛选 | ✅ 多选季节正确过滤 |
| 按颜色筛选 | ✅ 正确过滤 |
| 按标签组合筛选 | ✅ 多维度组合条件正确 |
| 删除被模板引用的衣物 | ✅ 提示引用关系，确认后移除 |
| 编辑衣物属性 | ✅ 修改后正确持久化 |

### 13.3 搭配模板验证

| 验证项 | 预期结果 |
|--------|---------|
| 手动创建搭配模板 | ✅ 衣物正确组合，数量限制生效 |
| 上装位只能放 1 件 | ✅ 超出时拒绝并提示 |
| 配饰位最多 3 件 | ✅ 超出时拒绝并提示 |
| 不同成员的衣物不能混搭 | ✅ 跨成员选择被阻止 |
| AI 推荐搭配的衣物来自实际衣物库 | ✅ 不出现不存在的衣物 ID |
| 删除模板后穿搭记录不受影响 | ✅ 快照完整保留 |

### 13.4 穿搭记录验证

| 验证项 | 预期结果 |
|--------|---------|
| 从模板创建穿搭记录 | ✅ 正确生成快照 |
| 修改模板后历史记录不变 | ✅ 快照数据不受影响 |
| 删除模板后历史记录不变 | ✅ 快照数据不受影响 |
| 同一成员同一天重复记录 | ✅ 覆盖更新，不产生重复 |
| 删除衣物后穿搭快照完整 | ✅ 快照数据不受影响 |
| AI 每日推荐基于天气 | ✅ 推荐内容与当日气温/天气匹配 |

### 13.5 用户体系验证

| 验证项 | 预期结果 |
|--------|---------|
| 手机号+验证码注册 | ✅ 正常注册并返回 Token |
| 重复手机号登录 | ✅ 返回已有用户 Token |
| 验证码 60 秒内重复发送 | ❌ 被拒绝 |
| 过期验证码 | ❌ 被拒绝 |
| 未登录访问 API | ❌ 返回 401 |
| 用户 A 无法查看用户 B 的数据 | ❌ 返回 403 或空数据 |

### 13.6 PWA 验证

| 验证项 | 预期结果 |
|--------|---------|
| 添加到手机桌面 | ✅ 图标、启动画面正常 |
| 离线访问已缓存页面 | ✅ Service Worker 生效 |
| 首屏加载时间 | ✅ 3G 网络下 < 2s |

---

## 附录 A：枚举值汇总

### Category（大类）

`UPPER` | `LOWER` | `UNDERWEAR` | `SHOES` | `OUTERWEAR` | `ACCESSORY`

### SubCategory（子类）

`TSHIRT` | `SHIRT` | `BLOUSE` | `SWEATSHIRT` | `HOODIE` | `SWEATER` | `TANK` | `POLO` | `TROUSERS` | `WIDE_PANTS` | `SHORTS` | `LEGGINGS` | `SKIRT` | `DRESS` | `BRA` | `UNDERPANTS` | `SOCKS` | `STOCKINGS` | `SNEAKERS` | `LEATHER` | `HEELS` | `FLATS` | `SANDALS` | `BOOTS` | `JACKET` | `COAT` | `DOWN` | `PUFFER` | `BLAZER` | `CARDIGAN` | `HAT` | `SCARF` | `BAG` | `BELT` | `SUNGLASSES` | `EARRINGS` | `NECKLACE` | `RING` | `HAIR_ACCESSORY`

### Color（颜色）

`WHITE` | `BLACK` | `LIGHT_GRAY` | `DARK_GRAY` | `RED` | `BLUE` | `NAVY` | `GREEN` | `ARMY_GREEN` | `YELLOW` | `ORANGE` | `PURPLE` | `PINK` | `BROWN` | `BEIGE` | `KHAKI` | `BURGUNDY` | `PALE_YELLOW` | `PATTERNED` | `MULTI`

### Season（季节）

`SPRING` | `SUMMER` | `AUTUMN` | `WINTER`

### Occasion（场景）

`CASUAL` | `BUSINESS` | `SPORT` | `FORMAL` | `HOME`

### Pattern（图案）

`SOLID` | `STRIPED` | `PLAID` | `PRINTED`

---

## 附录 B：已确认决策记录

| 编号 | 决策内容 | 决策理由 | 日期 |
|------|---------|---------|------|
| D-01 | 分类体系采用两级（大类+子类可选） | 平衡 AI 识别准确率与筛选粒度 | 2026-03-31 |
| D-02 | 上装与外套不合并 | 搭配逻辑中外套是叠加层，角色不同 | 2026-03-31 |
| D-03 | 颜色采用 20 色预定义色卡，单选 | 保证数据一致性，支持筛选 | 2026-03-31 |
| D-04 | 属性标签采用枚举多选 | 避免自由输入导致数据脏乱 | 2026-03-31 |
| D-05 | 材质标签 V1 不做 | 控制范围 | 2026-03-31 |
| D-06 | 季节标签支持多选 | 一件衣服可跨季节穿着 | 2026-03-31 |
| D-07 | 搭配模板每类最多 1 件，配饰最多 3 件 | 符合真实穿搭逻辑 | 2026-03-31 |
| D-08 | 搭配模板 V1 不跨成员共享 | 降低复杂度 | 2026-03-31 |
| D-09 | 穿搭记录采用快照模式 | 历史记录不受后续编辑影响 | 2026-03-31 |
| D-10 | 灰色拆为浅灰/深灰 | 穿搭中灰调分冷暖，筛选有意义 | 2026-03-31 |
| D-11 | 酒红、鹅黄独立成色 | 频率高且穿搭逻辑与相近色不同 | 2026-03-31 |
| D-12 | 子类补充女性衣物（BLOUSE/LEGGINGS/HEELS/FLATS 等） | 覆盖女性用户常见衣物类型 | 2026-03-31 |
| D-13 | 注册时默认创建一个成员（名称"我"，不可删除） | 降低首次使用门槛 | 2026-03-31 |
| D-14 | 场景标签和图案标签改为单选 | 图案互斥；场景从衣物标签移到搭配模板上 | 2026-03-31 |
| D-15 | 去背景恢复原方案，仅视觉识别走智谱 MCP | 去背景仍用 Remove.bg → Rembg | 2026-03-31 |
| D-16 | 新增 UNDERWEAR 大类 | 贴身衣物（内衣/内裤/袜子）不属于现有分类 | 2026-03-31 |
| D-17 | 配饰增加 EARRINGS/NECKLACE/RING | 覆盖常见首饰类型 | 2026-03-31 |
| D-18 | 场景（Occasion）从衣物标签移到搭配模板上 | 一件衣服本身没有场景属性，是搭配成套后才定位场景 | 2026-03-31 |