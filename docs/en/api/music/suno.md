---
title: Suno
---

# Suno

## Endpoint

`POST /suno/submit/music`

## Authentication

`Authorization: Bearer <your-api-key>`

## Minimal request

```json
{
  "prompt": "An upbeat Chinese pop song about a dancing cat",
  "mv": "chirp-hawk",
  "title": "Cat Dance",
  "tags": "romantic raga"
}
```

## Music creation request parameters

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `prompt` | string | Not marked required (shown in example) | None | Creative prompt, optionally including lyrics; up to 5,000 characters. |
| `title` | string | No | None | Track title. |
| `tags` | string | No | None | Style tags separated by ASCII commas; up to 1,000 characters. |
| `generation_type` | string | No | `TEXT` | Generation type. |
| `negative_tags` | string | No | Empty string | Styles to avoid; up to 1,000 characters. |
| `mv` | string | No | `chirp-hawk` | Model: `chirp-hawk`, `chirp-hawk-wild`, or `chirp-goose`. |
| `task_id` | string | No | None | Previous task ID used for continuation. |
| `continue_at` | number | No | None | Continuation start time in seconds; minimum 0. |
| `continue_clip_id` | string | No | None | Song/clip ID to continue. |
| `task` | string | No | `extend` | Task type; `extend` is the documented value. |

Apifox does not mark any fields as required; its example includes `prompt`. Generation is asynchronous and can be queried using the returned `task_id`.

## Lyrics generation

``POST /suno/submit/lyrics`` has an example containing `prompt` (string), but no complete schema or field constraints are published.

## Query task

``GET /suno/fetch/{task_id}`` requires the path parameter `task_id` (string). Apifox lists an empty success-response schema and does not specify status or asset fields.

## Response parameters

The create and query operations define HTTP `200` with empty JSON schemas. Apifox does not list the task ID, status, or audio URL structure; refer to the live response.

[Apifox API reference](https://apifox.omnirouters.com.cn/537839608e0)
