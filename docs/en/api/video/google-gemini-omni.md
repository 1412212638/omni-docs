---
title: Google Gemini Omni Native API
---

# Google Gemini Omni Native API

Native-format video API reference for OmniRouters.

## Authentication

`Authorization: Bearer <your-api-key>`

## Create task

`POST /v1beta/models/interactions`

### Minimal request

```json
{
  "model": "gemini-omni-1.2-flash",
  "input": "Generate a video introducing the Forbidden City.",
  "generation_config": {
    "video_config": { "task": "text_to_video" }
  },
  "response_format": {
    "type": "video",
    "aspect_ratio": "16:9"
  },
  "background": true
}
```

## Request format

This uses the Interactions-style API. Top-level fields include `model`, `input`, `generation_config`, `response_format`, and `background`. Text-to-video accepts text as `input`; multimodal or multi-turn workflows can use structured input.

## Query task

`GET /v1beta/models/interactions/{id}`

Use the task identifier returned by the create request.

## Apifox references

- [Create task](https://apifox.omnirouters.com.cn/535221175e0)
- [Query task](https://apifox.omnirouters.com.cn/535221178e0)
