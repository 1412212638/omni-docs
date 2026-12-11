---
title: Seedream 5.0 Pro
---

# Seedream 5.0 Pro

## Endpoint

`POST /v1/images/generations`

## Authentication

`Authorization: Bearer <your-api-key>`

## Minimal request

```json
{
  "model": "doubao-seedream-5.0-pro",
  "prompt": "A premium technology product advertisement",
  "size": "2K",
  "n": 1,
  "response_format": "url",
  "watermark": false,
  "output_format": "png"
}
```

## Request notes

The example uses `size`, `n`, `response_format`, `watermark`, and `output_format` alongside the required model and prompt.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/532369565e0)
