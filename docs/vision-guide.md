# 智谱 GLM-4.6V-Flash 视觉识别集成指南

> 来源：https://docs.bigmodel.cn/cn/guide/models/free/glm-4.6v-flash  
> 日期：2026-03-31  
> 服务商：智谱 AI（bigmodel.cn）

---

## 概述

GLM-4.6V-Flash 是 GLM 系列的多模态视觉模型**免费版本**，支持图片理解、视频理解、文档理解。

- **模型名**：`glm-4.6v-flash`
- **费用**：免费
- **API 端点**：`https://open.bigmodel.cn/api/paas/v4/chat/completions`
- **认证**：Bearer Token（API Key）
- **上下文窗口**：128K tokens
- **输入**：图片（URL 或 Base64）、文本
- **输出**：文本（JSON）
- **本项目用途**：衣物分类 + 颜色识别 + 标签识别

---

## API 调用方式

### 请求格式

```
POST https://open.bigmodel.cn/api/paas/v4/chat/completions
Authorization: Bearer {api_key}
Content-Type: application/json
```

### 请求体

```json
{
  "model": "glm-4.6v-flash",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "image_url",
          "image_url": {
            "url": "{base64_or_url}"
          }
        },
        {
          "type": "text",
          "text": "{prompt}"
        }
      ]
    }
  ]
}
```

### 图片输入方式

**方式一：Base64（推荐，本项目使用）**

```json
{
  "type": "image_url",
  "image_url": {
    "url": "data:image/jpeg;base64,/9j/4AAQ..."
  }
}
```

**方式二：公网 URL**

```json
{
  "type": "image_url",
  "image_url": {
    "url": "https://example.com/photo.jpg"
  }
}
```

### 响应格式

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "{json_string}"
      }
    }
  ]
}
```

---

## 本项目 Prompt 设计

### System Prompt

```
你是一个衣物属性识别助手。用户会提供一张衣物照片，你需要识别衣物的属性并返回固定 JSON 格式。

必须严格按照以下枚举值返回，不可自行编造：

## 大类（category）— 必填
UPPER（上装）、LOWER（下装）、UNDERWEAR（贴身衣物）、SHOES（鞋靴）、OUTERWEAR（外套）、ACCESSORY（配饰）

## 子类（subCategory）— 可选，可为 null
UPPER: TSHIRT( T恤)、SHIRT(衬衫)、BLOUSE(女士衬衫)、SWEATSHIRT(卫衣)、HOODIE(带帽卫衣)、SWEATER(毛衣)、TANK(背心)、POLO(POLO衫)
LOWER: TROUSERS(长裤)、WIDE_PANTS(阔腿裤)、SHORTS(短裤)、LEGGINGS(打底裤/瑜伽裤)、SKIRT(半身裙)、DRESS(连衣裙)
UNDERWEAR: BRA(内衣)、UNDERPANTS(内裤)、SOCKS(袜子)、STOCKINGS(丝袜/连裤袜)
SHOES: SNEAKERS(运动鞋)、LEATHER(皮鞋)、HEELS(高跟鞋)、FLATS(平底鞋)、SANDALS(凉鞋)、BOOTS(靴子)
OUTERWEAR: JACKET(夹克)、COAT(风衣)、DOWN(羽绒服)、PUFFER(棉服/面包服)、BLAZER(西装外套)、CARDIGAN(开衫)
ACCESSORY: HAT(帽子)、SCARF(围巾)、BAG(包包)、BELT(腰带)、SUNGLASSES(墨镜)、EARRINGS(耳夹/耳环)、NECKLACE(项链)、RING(戒指)、HAIR_ACCESSORY(发饰)

## 主色（primaryColor）— 必填
WHITE(白色)、BLACK(黑色)、LIGHT_GRAY(浅灰)、DARK_GRAY(深灰)、RED(红色)、BLUE(蓝色)、NAVY(藏蓝)、GREEN(绿色)、ARMY_GREEN(军绿)、YELLOW(黄色)、ORANGE(橙色)、PURPLE(紫色)、PINK(粉色)、BROWN(棕色)、BEIGE(米色)、KHAKI(卡其)、BURGUNDY(酒红)、PALE_YELLOW(鹅黄)、PATTERNED(花色/有印花)、MULTI(多色/拼色)

## 季节（seasons）— 多选，至少选一个
SPRING(春)、SUMMER(夏)、AUTUMN(秋)、WINTER(冬)

## 图案（pattern）— 必填
SOLID(纯色)、STRIPED(条纹)、PLAID(格子)、PRINTED(印花)

## 颜色判定规则
- 衣服有明显两种颜色各占一半 → MULTI
- 衣服有花纹但底色明显 → PATTERNED
- 颜色处于两色边界时 → 根据色温倾向归入最近色卡项

## 输出格式（严格 JSON，不要包含其他内容）
{
  "category": "UPPER",
  "subCategory": "SHIRT",
  "primaryColor": "BLUE",
  "seasons": ["SPRING", "AUTUMN"],
  "pattern": "SOLID"
}
```

### User Prompt

```
请识别这张衣物的属性。只返回 JSON，不要返回其他内容。
```

---

## 集成代码

```typescript
// src/ai/vision.ts

import { Category, SubCategory, Color, Season, Pattern } from '@/types/enums';

const API_URL = 'https://open.bigmodel.cn/api/paas/v4/chat/completions';
const API_KEY = process.env.ZHIPU_VISION_API_KEY!;
const MODEL = 'glm-4.6v-flash';

interface ClassifyResult {
  category: Category;
  subCategory: SubCategory | null;
  primaryColor: Color;
  seasons: Season[];
  pattern: Pattern;
}

function isValidEnum<T>(value: string, enumObj: Record<string, T>): value is T {
  return Object.values(enumObj).includes(value as T);
}

export async function classifyImage(imageBuffer: Buffer): Promise<ClassifyResult> {
  const base64 = imageBuffer.toString('base64');
  const imageUrl = `data:image/jpeg;base64,${base64}`;

  const response = await fetch(API_URL, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: MODEL,
      messages: [
        {
          role: 'system',
          content: SYSTEM_PROMPT, // 见上方 Prompt
        },
        {
          role: 'user',
          content: [
            { type: 'image_url', image_url: { url: imageUrl } },
            { type: 'text', text: '请识别这张衣物的属性。只返回 JSON，不要返回其他内容。' },
          ],
        },
      ],
    }),
  });

  if (!response.ok) {
    throw new Error(`Vision API error: ${response.status}`);
  }

  const data = await response.json();
  const content = data.choices[0].message.content;

  // 解析 JSON（模型可能在 JSON 前后加 markdown 代码块标记）
  const jsonStr = content.replace(/```json?\n?/g, '').replace(/```/g, '').trim();
  const result = JSON.parse(jsonStr);

  // 校验枚举值，非法值丢弃设为 null
  return {
    category: isValidEnum(result.category, Category) ? result.category : Category.UPPER,
    subCategory: isValidEnum(result.subCategory, SubCategory) ? result.subCategory : null,
    primaryColor: isValidEnum(result.primaryColor, Color) ? result.primaryColor : Color.BLACK,
    seasons: Array.isArray(result.seasons)
      ? result.seasons.filter((s: string) => isValidEnum(s, Season))
      : [],
    pattern: isValidEnum(result.pattern, Pattern) ? result.pattern : Pattern.SOLID,
  };
}
```

---

## 并行调用

与去背景并行（Promise.all），用原图识别：

```typescript
const [bgResult, classifyResult] = await Promise.all([
  removeBackground(imageBuffer),
  classifyImage(imageBuffer),
]);
```

---

## 错误处理

| 场景 | 处理 |
|------|------|
| API Key 无效 | 401 错误，检查环境变量 |
| 请求频繁 | 429 错误，指数退避重试 |
| 模型返回非 JSON | try/catch 解析失败，提示用户手动填写 |
| 枚举值非法 | 丢弃非法值，设为安全默认值 |
| 超时（>5s） | 取消请求，提示用户手动填写 |

---

## 环境变量

```env
ZHIPU_VISION_API_KEY=51086e8ce2004aae903d30507ae1f9ac.E4VUIFLYfvgzizKP
```

---

## 注意事项

- **免费模型**：`glm-4.6v-flash` 为免费版本，有速率限制
- **图片输入**：本项目使用 Base64 编码传入，不依赖公网 URL
- **思考模式**：本场景不需要开启 `thinking`（会增加延迟），不传即可
- **输出解析**：模型可能在 JSON 外包裹 markdown 代码块，需做清理
- **不支持同时输入文件、视频和图像**：本项目只用图片，无影响
