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

## Request body parameters

### Top-level fields

| Field | Type | Required | Default / constraints | Description |
| --- | --- | --- | --- | --- |
| `model` | string | Yes | Example: `doubao-seed-audio-1.5` | Model ID. |
| `content` | array | Yes | 1–8 items; body up to 128 MB | Inputs. Text-to-audio, reference generation, separation, and video dubbing are mutually exclusive task modes. |
| `audio_config` | object | No | See child fields below | Output settings; dubbing and separation support only `sample_rate`. |
| `dubbing_config` | object | Required for dubbing | Only for `dubbing_video` | Video dubbing settings. |
| `include` | string[] | No | None | Extra assets: `video_url`, `subtitles.srt`, `subtitles.jsonl`, `subtitles_source.srt`, `subtitles_source.jsonl`; availability depends on task. |
| `output_format` | string | No | `wav` | `wav`, `mp3`, `pcm`, or `ogg_opus`; OGG Opus requires 48 kHz. |
| `watermark` | boolean | No | `false` | Add a rhythm marker at the end of audio. |

### `content[]` item structure

| `type` | Required fields | Description |
| --- | --- | --- |
| `text` | `type`, `text` | Prompt; at most one, up to 10,000 characters (excess is truncated). Required for text-to-audio, reference generation, and separation; unsupported for dubbing. |
| `audio_url` | `type`, `role`, `audio_url.url` | `role`: `reference_audio` or `separate_audio`. URL accepts HTTP(S), base64, `speaker://`, or `file://`. Reference clips: 2–30 seconds, up to 6 and 180 seconds total; separation: one clip, 2–360 seconds. |
| `image_url` | `type`, `role`, `image_url.url` | `role` is `reference_image`. HTTP(S) or base64; jpeg/png/webp/bmp/tiff/gif/heic/heif. One image maximum; cannot combine with audio or video. |
| `video_url` | `type`, `role`, `video_url.url` | `role`: `reference_video` or `dubbing_video`. HTTP(S) or authorized TOS URL; media must meet the format, duration, resolution, frame-rate, and size constraints in Apifox. |

### Audio and dubbing settings

| Field | Type | Constraints / description |
| --- | --- | --- |
| `audio_config.loudness_rate` | integer | -50 to 100; default 0; unsupported for dubbing and separation. |
| `audio_config.pitch_rate` | integer | -12 to 12; default 0; unsupported for dubbing and separation. |
| `audio_config.sample_rate` | integer | 8000, 16000, 24000, 32000, 44100, or 48000 Hz; WAV/MP3/PCM default to 44100, OGG Opus requires 48000. |
| `audio_config.speech_rate` | integer | -50 to 100; default 0; unsupported for dubbing and separation. |
| `dubbing_config.target_language` | string | Required language code; includes zh, en, ja, ko, de, fr, pt-BR, etc. See Apifox for the full enum. |
| `dubbing_config.custom_subtitle` | object | External SRT settings with `format` (fixed to `srt`) and subtitle `url`; mutually exclusive with `glossaries`. |
| `dubbing_config.dialogue_enhancement` | string | `off`, `low`, `medium`, or `high`; default `off`. |
| `dubbing_config.glossaries` | object[] | Up to 20 entries; mutually exclusive with `custom_subtitle`. Each item requires `source`; `target` supplies its translation. |

## Response parameters

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Request ID. |
| `model` | string | Model version actually used. |
| `created` | integer | Creation time as Unix seconds. |
| `audio_config` | object | Effective loudness, pitch, sample rate, and speech rate. |
| `content.audios` | object[] | Audio assets with `url`; separated tracks may also include `description` and `type`. URLs last 24 hours and allow up to 100 downloads. |
| `content.subtitles` | object[] | Subtitle assets returned per `include`, with `format` and `url`. |
| `content.subtitles_source` | object[] | Source-speech subtitle assets for video dubbing. |
| `content.video_url` | string | Video asset URL when requested through `include`. |
| `dubbing_config` | object | Effective dubbing language configuration. |
| `output_format` | string | Actual output format. |
| `usage.duration_ms` | integer | Original output duration in milliseconds; billing usage basis. |
| `usage.final_duration_ms` | integer | Post-processed duration in milliseconds. |
| `error` | object | Request-level error containing `code` and `message`; omitted on success. |

[Apifox API reference](https://apifox.omnirouters.com.cn/543996493e0)
