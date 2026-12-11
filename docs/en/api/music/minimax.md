---
title: MiniMax Music 2.0
---

# MiniMax Music 2.0

## Endpoint

`POST /v1/chat/completions`

## Authentication

`Authorization: Bearer <your-api-key>`

## Minimal request

```json
{
  "model": "minimaxmusic-2.0",
  "messages": [{ "role": "user", "content": "Create a joyful song." }],
  "metadata": { "lyrics": "The ocean is full of water..." }
}
```

## Request body parameters

The Apifox reference currently provides an example but no complete JSON Schema. The table separates fields confirmed by the example from undefined details.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | Shown in example | Example: `minimaxmusic-2.0`. |
| `messages` | array | Shown in example | Chat Completions-style message array. |
| `messages[].role` | string | Shown in example | Example uses `user`. |
| `messages[].content` | string | Shown in example | Music-generation prompt. |
| `metadata` | object | Optional | Used for lyrics in the example. |
| `metadata.lyrics` | string | Optional | Lyrics text. |

## Response parameters

Apifox defines only HTTP `200` with an empty JSON schema and lists no response fields. Refer to the live response; this page does not infer undocumented fields.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/532306186e0)
