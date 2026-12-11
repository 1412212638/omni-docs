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

## Request notes

MiniMax Music 2.0 uses a Chat Completions-style request. Provide the prompt in `messages`; optional lyrics can be supplied in `metadata.lyrics`.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/532306186e0)
