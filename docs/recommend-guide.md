# 智谱 GLM-4.7-Flash 搭配推荐集成指南

> 来源：https://docs.bigmodel.cn/cn/guide/models/free/glm-4.7-flash  
> 日期：2026-03-31  
> 服务商：智谱 AI（bigmodel.cn）

---

## 概述

GLM-4.7-Flash 是智谱 30B 级 SOTA 文本模型**免费版本**，支持思考模式、结构化输出、Function Call。

- **模型名**：`glm-4.7-flash`
- **费用**：免费
- **API 端点**：`https://open.bigmodel.cn/api/paas/v4/chat/completions`
- **认证**：Bearer Token（API Key，与视觉识别共用同一个 Key）
- **上下文窗口**：200K tokens
- **最大输出**：128K tokens
- **输入/输出**：纯文本
- **本项目用途**：搭配推荐、每日穿搭推荐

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
  "model": "glm-4.7-flash",
  "messages": [
    { "role": "system", "content": "{system_prompt}" },
    { "role": "user", "content": "{user_prompt}" }
  ],
  "temperature": 0.7,
  "max_tokens": 4096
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

> 注意：不开启 `thinking` 模式（搭配推荐不需要），直接拿 `content` 即可。

---

## 本项目 Prompt 设计

### 搭配推荐 System Prompt

```
你是一个专业的服装搭配师。根据用户的衣物库，为用户推荐搭配方案。

## 搭配规则
- 每套搭配必须包含：1件上装(UPPER)、1件下装(LOWER)、1件鞋(SHOES)
- 可选包含：1件外套(OUTERWEAR)、最多3件配饰(ACCESSORY)
- 同一套搭配中的衣物颜色要协调，避免超过3种主色
- 季节要匹配：春季选轻薄、秋季选适度厚度、夏季选透气、冬季选保暖

## 输入格式
你会收到用户的衣物列表（JSON），每件衣物包含：id、category、subCategory、primaryColor、seasons、pattern

## 输出格式（严格 JSON）
{
  "suggestions": [
    {
      "name": "搭配方案名称",
      "items": ["衣物id1", "衣物id2", ...],
      "reason": "搭配理由"
    }
  ]
}

## 要求
- 推荐2-3套方案
- 每件衣物id必须来自输入列表，不可编造
- 每套方案附带搭配理由
- 理由要具体，比如"蓝色衬衫搭配卡其色长裤，适合春季休闲场景"
```

### 每日穿搭推荐 System Prompt

```
你是一个专业的服装搭配师。根据用户当日天气、衣物库和近期穿搭记录，推荐今日穿搭方案。

## 搭配规则
- 每套搭配必须包含：1件上装(UPPER)、1件下装(LOWER)、1件鞋(SHOES)
- 可选包含：1件外套(OUTERWEAR)、最多3件配饰(ACCESSORY)
- 根据气温选择合适厚度的衣物
- 尽量避免与近7天穿搭重复

## 输入格式
你会收到：
1. 当日天气信息（温度、天气状况）
2. 用户衣物列表（JSON）
3. 近7天穿搭记录（已穿过的衣物id）

## 输出格式（严格 JSON）
{
  "suggestions": [
    {
      "name": "今日穿搭方案名称",
      "items": ["衣物id1", "衣物id2", ...],
      "reason": "搭配理由（要提到天气因素）"
    }
  ]
}

## 要求
- 推荐2-3套方案
- 理由中必须体现天气因素，比如"今日18°C晴天，适合穿轻薄外套"
- 尽量不使用近7天已穿过的衣物作为核心单品
- 每件衣物id必须来自输入列表
```

---

## 集成代码

```typescript
// src/ai/recommend.ts

const API_URL = 'https://open.bigmodel.cn/api/paas/v4/chat/completions';
const API_KEY = process.env.ZHIPU_GLM_API_KEY!;
const MODEL = 'glm-4.7-flash';

interface OutfitSuggestion {
  name: string;
  items: string[];
  reason: string;
}

interface WardrobeItem {
  id: string;
  category: string;
  subCategory: string | null;
  primaryColor: string;
  seasons: string[];
  pattern: string;
}

interface DailyRecommendParams {
  wardrobe: WardrobeItem[];
  weather: { temp: number; condition: string };
  recentOutfitItemIds: string[];
}

interface RecommendParams {
  wardrobe: WardrobeItem[];
  occasion?: string;
  season?: string;
}

function buildWardrobeText(wardrobe: WardrobeItem[]): string {
  return JSON.stringify(wardrobe.map(item => ({
    id: item.id,
    category: item.category,
    subCategory: item.subCategory,
    primaryColor: item.primaryColor,
    seasons: item.seasons,
    pattern: item.pattern,
  })));
}

async function callGLM(systemPrompt: string, userPrompt: string): Promise<OutfitSuggestion[]> {
  const response = await fetch(API_URL, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: MODEL,
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user', content: userPrompt },
      ],
      temperature: 0.7,
      max_tokens: 4096,
    }),
  });

  if (!response.ok) {
    throw new Error(`GLM API error: ${response.status}`);
  }

  const data = await response.json();
  const content = data.choices[0].message.content;

  const jsonStr = content.replace(/```json?\n?/g, '').replace(/```/g, '').trim();
  const result = JSON.parse(jsonStr);

  return result.suggestions || [];
}

/** 服务端校验：推荐方案的衣物 ID 是否合法且遵守槽位规则 */
export function validateSuggestions(
  suggestions: OutfitSuggestion[],
  wardrobe: WardrobeItem[],
): OutfitSuggestion[] {
  const validIds = new Set(wardrobe.map(item => item.id));
  const validCategories = new Set(wardrobe.map(item => item.category));

  return suggestions.filter(suggestion => {
    const items = suggestion.items.filter(id => validIds.has(id));
    if (items.length < 3) return false; // 至少 3 件

    const itemCategories = items.map(id => wardrobe.find(w => w.id === id)!.category);

    // 必须包含上装+下装+鞋
    const hasUpper = itemCategories.includes('UPPER');
    const hasLower = itemCategories.includes('LOWER');
    const hasShoes = itemCategories.includes('SHOES');
    if (!hasUpper || !hasLower || !hasShoes) return false;

    // 配饰最多 3 件
    const accessoryCount = itemCategories.filter(c => c === 'ACCESSORY').length;
    if (accessoryCount > 3) return false;

    // 每种非配饰类型最多 1 件
    const nonAccessoryCategories = itemCategories.filter(c => c !== 'ACCESSORY');
    const uniqueCategories = new Set(nonAccessoryCategories);
    if (uniqueCategories.size !== nonAccessoryCategories.length) return false;

    return true;
  }).map(suggestion => ({
    ...suggestion,
    items: suggestion.items.filter(id => validIds.has(id)),
  }));
}

/** 搭配推荐 */
export async function suggestOutfit(params: RecommendParams): Promise<OutfitSuggestion[]> {
  const wardrobeText = buildWardrobeText(params.wardrobe);

  let userPrompt = `我的衣物列表：\n${wardrobeText}\n\n请为我推荐搭配方案。`;
  if (params.occasion) userPrompt += `\n场景偏好：${params.occasion}`;
  if (params.season) userPrompt += `\n季节偏好：${params.season}`;

  const suggestions = await callGLM(RECOMMEND_SYSTEM_PROMPT, userPrompt);
  return validateSuggestions(suggestions, params.wardrobe);
}

/** 每日穿搭推荐 */
export async function suggestDailyOutfit(params: DailyRecommendParams): Promise<OutfitSuggestion[]> {
  const wardrobeText = buildWardrobeText(params.wardrobe);

  const userPrompt = `今日天气：${params.weather.temp}°C，${params.weather.condition}

我的衣物列表：
${wardrobeText}

近7天已穿过的衣物ID：${JSON.stringify(params.recentOutfitItemIds)}

请为我推荐今日穿搭方案。`;

  const suggestions = await callGLM(DAILY_RECOMMEND_SYSTEM_PROMPT, userPrompt);
  return validateSuggestions(suggestions, params.wardrobe);
}
```

---

## 与视觉识别的区别

| 维度 | 视觉识别 | 搭配推荐 |
|------|---------|---------|
| 模型 | `glm-4.6v-flash` | `glm-4.7-flash` |
| 输入 | 图片 + 文本 | 纯文本 |
| API 端点 | 相同 | 相同 |
| API Key | 相同 | 相同 |
| 开启思考模式 | 否 | 否 |
| temperature | 不设 | 0.7（适度创意） |
| 超时 | 5s | 10s（推理更复杂） |

---

## 错误处理

| 场景 | 处理 |
|------|------|
| API Key 无效 | 401 错误，检查环境变量 |
| 请求频繁 | 429 错误，指数退避重试 |
| 模型返回非 JSON | try/catch 解析失败，返回空列表 |
| 推荐方案校验不通过 | 过滤非法方案，返回剩余合法方案 |
| 校验后无合法方案 | 返回空列表，提示"推荐服务暂时不可用" |
| 超时（>10s） | 取消请求，提示用户重试 |

---

## 环境变量

```env
ZHIPU_GLM_API_KEY=51086e8ce2004aae903d30507ae1f9ac.E4VUIFLYfvgzizKP
```

> 与视觉识别共用同一个 API Key。

---

## 注意事项

- **免费模型**：有速率限制，单用户日调用上限建议 10 次（通过 Vercel KV 计数控制）
- **不开启思考模式**：搭配推荐不需要深度推理，`thinking` 参数不传，减少延迟
- **温度设 0.7**：需要一定创意但不过于随机
- **服务端必须校验**：模型可能返回不存在的衣物 ID 或违反搭配规则的方案，必须过滤
- **上下文够大**：200K tokens 足够传入完整衣物库（几百件衣物没问题）
