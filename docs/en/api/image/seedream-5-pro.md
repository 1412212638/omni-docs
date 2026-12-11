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

## Request body parameters

Apifox provides a request example but no field schema; requiredness and valid ranges are not specified there.

| Field | Type | Example / description |
| --- | --- | --- |
| `model` | string | `doubao-seedream-5.0-pro`. |
| `prompt` | string | Image-generation prompt. |
| `size` | string | Example: `2K`. |
| `n` | integer | Number of images; example: `1`. |
| `response_format` | string | Example: `url`. |
| `watermark` | boolean | Whether to add a watermark; example is `false`. |
| `output_format` | string | Output format; example: `png`. |

## Response parameters

Apifox defines only an empty JSON schema for HTTP `200`; response fields are not listed.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/532369565e0)
