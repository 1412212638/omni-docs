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

## Request body parameters

Apifox provides an example but does not declare a request-field schema. The following describes example fields and is not a complete set of constraints.

| Field | Type | Required | Example / description |
| --- | --- | --- | --- |
| `model` | string | Shown in example | `qwen-image-3.0`. |
| `prompt` | string | Shown in example | Text instruction for image generation or editing. |
| `images` | string[] | Optional | Reference image URL array; used for editing in the example. |
| `size` | string | Optional | Example: `1328x1328`. |
| `prompt_extend` | boolean | Optional | Whether to expand the prompt; example is `true`. |
| `watermark` | boolean | Optional | Whether to add a watermark; example is `false`. |

## Response parameters

Apifox defines only an empty JSON schema for HTTP `200`; response fields are not listed.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/532369561e0)
