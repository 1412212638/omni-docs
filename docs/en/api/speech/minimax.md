---
title: MiniMax 语音合成（官方原生格式）
---

# MiniMax 语音合成（官方原生格式）

## Endpoint

`POST /v1/t2a_v2`

## Authentication

`Authorization: Bearer <your-api-key>`

## Minimal request

```json
{
  "model": "speech-2.8-hd",
  "text": "Hello, welcome to OmniRouters.",
  "stream": false,
  "voice_setting": {
    "voice_id": "male-qn-qingse",
    "speed": 1,
    "vol": 1,
    "pitch": 0
  },
  "audio_setting": {
    "sample_rate": 32000,
    "bitrate": 128000,
    "format": "mp3",
    "channel": 1
  },
  "output_format": "hex"
}
```

## Request notes

Set `model` and `text`; configure voice characteristics in `voice_setting` and encoded audio in `audio_setting`. Non-streaming responses can use `url` or `hex`; streaming output uses `hex`.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/536879043e0)
