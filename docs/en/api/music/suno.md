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

## Request notes

Suno music generation is asynchronous. Submit a task, then poll `/suno/fetch/{task_id}` with the returned task ID. The API also provides `/suno/submit/lyrics` for lyric generation.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/537839608e0)
