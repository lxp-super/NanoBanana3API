# NanoBanana3API
NanoBanana3 Low-Price API | Precision Drawing + Local Editing, 8K HD, Stable Text Rendering, Ideal for Bulk AI Image Generation
# Google Nano Banana 3 × 聚合API（juhe.online）

> **Google Nano Banana 3**（模型 ID：`gemini-nano-banana-3`）已在 [聚合API](https://api.juhe.online) 上线。  
> 支持原生透明背景、图层分解、对象分割、检索增强生成，以及 **1K / 2K / 4K / 8K** 分辨率配置。  
> 聚合API 提供 **OpenAI 兼容** 与 **Gemini 原生** 双协议入口，一套 Key 即可对接。

| 项目 | 说明 |
|------|------|
| 平台 | [聚合API](https://api.juhe.online) — 稳定高速的 AI 大模型接口平台 |
| 模型 | `gemini-nano-banana-3` |
| 模型详情 / 价格 | [pricing?keyword=gemini-nano-banana-3](https://api.juhe.online/pricing?keyword=gemini-nano-banana-3) |
| API Base | `https://api.juhe.online` |
| 开发文档 | [docs.juhe.online](https://docs.juhe.online) |
| 支持的端点类型 | `openai`、`gemini` |
| 计费类型 | 按次 / 按张（以定价页实时标价为准） |
| 异步队列 | **不支持**（同步返回图像结果） |

> **价格说明**：请以模型详情页实时价格为准。系统配置中存在 `8K` 相关倍率字段时，**8K 可能高于基础档位**，下单前务必在 [定价页](https://api.juhe.online/pricing?keyword=gemini-nano-banana-3) 核对当前分组价格（含优惠分组如 `Discounted-Banana-*`）。

---
![Uploading d5c06285c8bde34d6d1ea6d273c807ed.jpg…]()

## 模型能力一览

官方描述（平台展示）：图像生成与对话式编辑，具备原生 alpha 透明、图层分解、对象分割、基于搜索的生成，以及在 1K～8K 下可配置的思维过程。

结合对接实践，可概括为五大生产向能力：

1. **超清文生图（最高 8K）** — `image_size` / `imageSize`：`1K` / `2K` / `4K` / `8K`
2. **原生透明背景** — `background: TRANSPARENT`，适合贴纸、抠图、合成
3. **超分放大** — 直超分（`task: UPSCALE`）或「图 + 提示词」修复增强
4. **多图层** — 提示词拆层（推荐）；`SVG_LAYERING` 需注意当前限制
5. **多模态参考** — 参考图、PDF、短视频参与生图

---

## 聚合API 对接方式

鉴权：

```http
Authorization: Bearer <YOUR_JUHE_ONLINE_API_KEY>
```

模型名：

```text
gemini-nano-banana-3
```

Base URL：

```text
https://api.juhe.online
```

### 1）OpenAI Images · Generations（推荐上手）

```http
POST https://api.juhe.online/v1/images/generations
Content-Type: application/json
```

```json
{
  "model": "gemini-nano-banana-3",
  "prompt": "晨光下的海边灯塔，电影感宽画幅，超清细节",
  "image_size": "2K",
  "aspect_ratio": "16:9",
  "n": 1
}
```

常用顶层字段：`prompt`、`image`、`image_size`、`aspect_ratio`、`background`、`task`、`output_format`。

适合：已有 OpenAI SDK / 兼容客户端，改 Base URL + 模型名即可。

### 2）Gemini 原生 · generateContent

```http
POST https://api.juhe.online/v1beta/models/gemini-nano-banana-3:generateContent
Content-Type: application/json
```

关键结构：

- `contents[].parts[]`：文本 / `inlineData`（图、PDF、视频）
- `generationConfig.imageConfig`：`imageSize`、`aspectRatio`、`background`、`task`
- `generationConfig.responseModalities`：需包含 `IMAGE`
- `generationConfig.responseFormat.image.mimeType`：如 `image/png`

适合：需要 `imageMetadata.referenceType`（如 `BASE_IMAGE` / `MASK`）等原生能力。

### 3）Chat 生图 · chat/completions

```http
POST https://api.juhe.online/v1/chat/completions
Content-Type: application/json
```

图像参数放在 `extra_body.google`：

```json
{
  "model": "gemini-nano-banana-3",
  "stream": false,
  "messages": [
    { "role": "user", "content": "一只橙色柴犬贴纸，干净边缘，适合合成" }
  ],
  "extra_body": {
    "google": {
      "image_config": {
        "aspect_ratio": "1:1",
        "image_size": "2K",
        "background": "TRANSPARENT"
      },
      "response_format": {
        "image": { "mimeType": "image/png" }
      }
    }
  }
}
```

多模态时，在 `messages[].content` 中使用：

| 类型 | Chat 字段 |
|------|-----------|
| 参考图 | `type: "image_url"` |
| PDF | `type: "file"` + `filename` + `file_data`（可为 URL） |
| 视频 | `type: "video_url"`，**值为字符串 URL**（不要写成 `{ "url": "..." }`） |

### 字段对照

| OpenAI Images / Chat | Gemini 原生 |
|----------------------|-------------|
| `image_size` | `generationConfig.imageConfig.imageSize` |
| `aspect_ratio` | `imageConfig.aspectRatio`（**UPSCALE 时禁止**） |
| `background` | `imageConfig.background` |
| `task` | `imageConfig.task`（`UPSCALE` / `SVG_LAYERING`） |
| `output_format`（如 `png`） | `responseFormat.image.mimeType` |
| `image` / `image_url` | `parts[].inlineData` |

---

## 五大场景怎么调

### ① 文生图（可选最高 8K）

```json
{
  "model": "gemini-nano-banana-3",
  "prompt": "Clean product poster, soft studio light",
  "image_size": "8K",
  "aspect_ratio": "2:3",
  "n": 1
}
```

> 调用前请在定价页确认 **8K 是否另计倍率**。

### ② 透明背景

- 设 `background: "TRANSPARENT"`
- 建议同时指定 PNG：`output_format: "png"` 或 `mimeType: "image/png"`

### ③ 超分

**Mode A · 直超分（`task: UPSCALE`）**

- 只传输入图，**不要**再带文案
- **不要**传 `aspect_ratio`
- 用 `image_size` 指定目标分辨率；冲 8K 时建议输入图 ≥ 2K

```json
{
  "model": "gemini-nano-banana-3",
  "task": "UPSCALE",
  "image": "https://example.com/input-2k.png",
  "image_size": "8K"
}
```

**Mode B · 提示词超分 / 修复**

- 传「图 + 文案」，**不要**设 `UPSCALE`

### ④ 多图层

- **推荐**：参考图 + 明确拆层提示词，不必设 `task`；可能返回多张图
- `task: "SVG_LAYERING"`：当前部分路径可能返回 400，生产请优先用提示词拆层

### ⑤ PDF / 视频参考

- 纯参考图：OpenAI / Gemini / Chat 均可
- **PDF / 视频优先原生或 Chat**
- 原生 PDF：`inlineData.mimeType: "application/pdf"`，Base64 **不要**带 `data:` 前缀
- Chat 视频：

```json
{
  "type": "video_url",
  "video_url": "https://example.com/clip.mp4"
}
```

---

## 注意事项（聚合API 对接必读）

1. **以本站定价页为准**  
   不同分组（如 `Aistudio-Gemini-*`、`Vertex-Gemini-*`、`Discounted-Banana-*`）价格可能不同；8K 可能有额外倍率。详见  
   [模型详情](https://api.juhe.online/pricing?keyword=gemini-nano-banana-3)。

2. **同步接口，注意超时**  
   无异步任务队列；2K/4K/8K 与多模态请求耗时更长，请调高客户端 timeout。

3. **UPSCALE 约束**  
   `task: UPSCALE`：无文案、无画幅、必须有输入图。提示词超分则不要带 `UPSCALE`。

4. **`SVG_LAYERING` 可能失败**  
   可能报：`Multi-turn requests are not supported when image_config.task is SVG_LAYERING.`  
   日常拆层用提示词多图层。

5. **透明背景请指定 PNG**  
   只设 `TRANSPARENT` 而不指定 PNG，可能得不到透明通道。

6. **Chat 视频字段**  
   `video_url` 必须是字符串，不要包成对象。

7. **原生 inlineData**  
   Base64 无 `data:` 前缀；`mimeType` 与真实类型一致。

8. **IMAGE token 参考（实测量级，非账单）**  

   | 档位 | IMAGE 输出 token（参考） |
   |------|--------------------------|
   | 1K | 1120 |
   | 2K | 1680 |
   | 4K | 3780 |
   | 8K | 11340 |

   多图层按张累加。实际扣费以聚合API 账单 / 定价页为准。

9. **端点选择**  
   平台标注支持 `openai` 与 `gemini`。简单出图优先 `/v1/images/generations`；需要 MASK / PDF / 视频精细控制时用原生或 Chat。

---

## 最小可跑通示例（curl）

```bash
curl https://api.juhe.online/v1/images/generations \
  -H "Authorization: Bearer $JUHE_ONLINE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-nano-banana-3",
    "prompt": "Clean product poster, soft studio light, premium SaaS style",
    "image_size": "2K",
    "aspect_ratio": "2:3",
    "n": 1
  }'
```

---

## 相关链接

| 说明 | 链接 |
|------|------|
| 控制台 / 首页 | https://api.juhe.online |
| Banana 3 模型详情 | https://api.juhe.online/pricing?keyword=gemini-nano-banana-3 |
| API 开发文档 | https://docs.juhe.online |

---

## 一句话总结

在 **聚合API** 上使用 **Google Nano Banana 3**，把 Base URL 设为 `https://api.juhe.online`、模型设为 `gemini-nano-banana-3`，即可用 OpenAI Images 或 Gemini 原生协议调用。上线前务必核对 [定价页](https://api.juhe.online/pricing?keyword=gemini-nano-banana-3)（尤其是分组价与 8K 倍率），并注意 UPSCALE 约束、透明 PNG 与同步超时。
