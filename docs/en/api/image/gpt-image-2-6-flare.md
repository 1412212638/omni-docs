---
title: GPT Image 2.6 Flare Generation
---

# GPT Image 2.6 Flare Generation

Generate images from a text prompt with `gpt-image-2.6-flare`.

## Endpoint

`POST /v1/images/generations`

## Minimal request

```bash
curl https://omnirouters.com/v1/images/generations \
  -H "Authorization: Bearer $OMNIROUTERS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2.6-flare",
    "prompt": "A wildflower in a glass vase on a sunny windowsill"
  }'
```

## Request body

Only `model` and `prompt` are required.

| Field | Type | Description |
| --- | --- | --- |
| `model` | `string` | Set to `gpt-image-2.6-flare`. |
| `prompt` | `string` | Text description of the image, up to 32,000 characters. |
| `n` | `integer` | Image count, 1–10; default: 1. SVG requires 1. For GIF, the count contributes to the request pixel budget. |
| `size` | `string` | Default: `auto`. For `WIDTHxHEIGHT`, both dimensions must be multiples of 16 and the aspect ratio must be between 1:3 and 3:1. Supported examples include `3840x2160` and `2160x3840`. For GIF, this is the per-frame size. |
| `quality` | `string` | One of `low`, `medium`, `high`, `xhigh`, or `max`. For SVG, controls reference-image quality. |
| `complexity` | `string` | Composition planning complexity: `low`, `medium`, or `high`; default: `high`. |
| `background` | `string` | One of `transparent`, `opaque`, or `auto`; default: `auto`. Transparent backgrounds require PNG or WebP. |
| `moderation` | `string` | Use `low` for less restrictive filtering or `auto` for default moderation. |
| `output_format` | `string` | One of `png`, `jpeg`, `webp`, `gif`, or `svg`; default: `png`. |
| `output_compression` | `integer` | Compression level from 0 to 100; default: 100. Only for JPEG and WebP. |
| `svg` | `object` | SVG-only configuration. Requires `svg.model`. |
| `svg.model` | `string` | A GPT text model that is available on the platform and accessible to the current API key. |
| `svg.reasoning.effort` | `string` | Optional: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`. |
| `frame_count` | `integer` | GIF only: 2–16 frames; default: 9. |
| `frame_duration_ms` | `integer` | GIF only: 20–2,000 ms per frame; default: 200. Rounded to the nearest 10 ms. |

GIF does not support streaming, `partial_images`, or custom `output_compression`.

## Response body

The reference lists HTTP `200` with a JSON object but does not specify the response fields.

[Apifox reference](https://apifox.omnirouters.com.cn/537807585e0)
