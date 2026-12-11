---
title: MiniMax Native API
---

# MiniMax Native API

Native-format video API reference for OmniRouters.

## Authentication

`Authorization: Bearer <your-api-key>`

## Create task

`POST /v2/video_generation`

### Minimal request

```json
{
  "model": "minimax-h3",
  "content": [
    { "type": "text", "text": "A cat running across a meadow" }
  ],
  "duration": 5,
  "resolution": "768P",
  "ratio": "16:9"
}
```

## Request format

The `content` array carries text and multimodal assets. The example uses model `minimax-h3`, resolution `768P`, and aspect ratio field `ratio`. Optional fields include prompt expansion settings; use fields supported by the selected model.

## Query task

`GET /v2/video_generation/{task_id}`

Use the task identifier returned by the create request.

## Apifox references

- [Create task](https://apifox.omnirouters.com.cn/536691483e0)
- [Query task](https://apifox.omnirouters.com.cn/536691492e0)
