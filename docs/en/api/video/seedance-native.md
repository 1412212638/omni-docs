---
title: Seedance Native API
---

# Seedance Native API

Native-format video API reference for OmniRouters.

## Authentication

`Authorization: Bearer <your-api-key>`

## Create task

`POST /api/v3/contents/generations/tasks`

### Minimal request

```json
{
  "model": "doubao-seedance-2.5",
  "content": [
    {
      "type": "text",
      "text": "A bright, colorful product commercial with a fast-paced edit."
    }
  ],
  "generate_audio": true,
  "ratio": "16:9",
  "duration": 15
}
```

## Request format

The request uses `model` and `content`. Text items use `type: "text"` and `text`; image, video, and audio items can also be supplied with a role. Other top-level options include `generate_audio`, `ratio`, `duration`, `resolution`, `watermark`, `output_format`, and task-type guidance.

## Query task

`GET /api/v3/contents/generations/tasks/{task_id}`

Use the task identifier returned by the create request.

## Apifox references

- [Create task](https://apifox.omnirouters.com.cn/531113891e0)
- [Query task](https://apifox.omnirouters.com.cn/531113892e0)
