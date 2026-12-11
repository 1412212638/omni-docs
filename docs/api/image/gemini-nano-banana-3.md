---
title: Gemini Nano Banana 3
---

# Gemini Nano Banana 3

## 接口

`POST /v1beta/models/gemini-nano-banana-3:generateContent`

模型 ID 写在 URL 中，不放在 JSON 请求体里。以下示例使用指定的模型 ID 和 Nano Banana 请求格式，尚未实测该型号路由。

## 最小请求示例

```bash
curl 'https://omnirouters.com/v1beta/models/gemini-nano-banana-3:generateContent' \
  -H "Authorization: Bearer $OMNIROUTERS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [{
      "role": "user",
      "parts": [{"text": "Draw a botanical illustration of a magnolia branch."}]
    }]
  }'
```

## 请求体

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `contents` | `array` | 必填，至少一项。 |
| `contents[].role` | `string` | 固定为 `user`。 |
| `contents[].parts` | `array` | 必填，至少一个内容片段。 |
| `contents[].parts[].text` | `string` | 非空文本提示词。 |
| `tools` | `array` | 可选。传入 `[{"google_search": {}}]` 启用 Google 搜索工具。 |
| `generationConfig.responseModalities` | `array` | 可选，支持 `TEXT` 和 `IMAGE`；默认同时返回两种模态。 |
| `generationConfig.imageConfig.aspectRatio` | `string` | 可选，默认 `1:1`。支持 `1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`4:5`、`5:4`、`9:16`、`16:9`、`21:9`。 |
| `generationConfig.imageConfig.imageSize` | `string` | 可选，支持 `512`、`1K`、`2K`、`4K`，默认 `1K`。 |

## 返回参数

通用接口参考列出的成功响应为 HTTP `200`，响应体为 JSON 对象，未定义具体字段。

[Apifox Nano Banana 接口参考](https://apifox.omnirouters.com.cn/539911362e0)
