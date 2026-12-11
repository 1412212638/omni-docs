---
title: Doubao SeedAudio 1.5
---

# Doubao SeedAudio 1.5

## Endpoint

`POST /api/v3/contents/generations`

## Authentication

`Authorization: Bearer <your-api-key>`

## Minimal request

```json
{
  "model": "doubao-seed-audio-1.5",
  "content": [{
    "type": "text",
    "text": "Compose gentle instrumental music with piano and strings."
  }],
  "output_format": "wav",
  "audio_config": {
    "sample_rate": 44100,
    "speech_rate": 0,
    "loudness_rate": 0,
    "pitch_rate": 0
  },
  "watermark": true
}
```

## Request notes

`content` can carry text and supported audio, image, or video references. `audio_config` controls output audio parameters; optional `include` requests generated assets such as video or subtitles when supported by the task.

## Response

The successful response is documented as HTTP `200` with a JSON object; see the Apifox reference for the full response schema.

[Apifox API reference](https://apifox.omnirouters.com.cn/543996493e0)
