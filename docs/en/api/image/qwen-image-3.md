---
title: Qwen Image 3.0
---

# Qwen Image 3.0

## Endpoint

`POST /v1/images/generations`

## Authentication

`Authorization: Bearer <your-api-key>`

## Minimal request

```json
{
  "model": "qwen-image-3.0",
  "prompt": "A cinematic product portrait",
  "size": "1328x1328",
  "prompt_extend": true,
  "watermark": false
}
```

## Request notes

The reference example supports `prompt`, optional reference `images`, `size`, `prompt_extend`, and `watermark`.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/532369561e0)
