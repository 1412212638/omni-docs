---
title: Gemini Nano Banana 3
---

# Gemini Nano Banana 3

## Endpoint

`POST /v1beta/models/gemini-nano-banana-3:generateContent`

The model ID goes in the URL, not in the JSON body. The example uses the supplied model ID with the Nano Banana request format; the model-specific route has not been tested with a live request.

## Minimal request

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

## Request body

| Field | Type | Description |
| --- | --- | --- |
| `contents` | `array` | Required. At least one item. |
| `contents[].role` | `string` | Set to `user`. |
| `contents[].parts` | `array` | Required. At least one content part. |
| `contents[].parts[].text` | `string` | Non-empty text prompt. |
| `tools` | `array` | Optional. Use `[{"google_search": {}}]` to enable Google Search. |
| `generationConfig.responseModalities` | `array` | Optional. Supports `TEXT` and `IMAGE`; defaults to both. |
| `generationConfig.imageConfig.aspectRatio` | `string` | Optional; defaults to `1:1`. Supported: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, and `21:9`. |
| `generationConfig.imageConfig.imageSize` | `string` | Optional. Supports `512`, `1K`, `2K`, and `4K`; defaults to `1K`. |

## Response body

The shared reference lists HTTP `200` with a JSON object but does not define response fields.

[Apifox Nano Banana reference](https://apifox.omnirouters.com.cn/539911362e0)
