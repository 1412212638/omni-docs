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

## Request body parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | Yes | `speech-2.8-hd`, `speech-2.8-turbo`, `speech-2.6-hd`, `speech-2.6-turbo`, `speech-02-hd`, `speech-02-turbo`, `speech-01-hd`, or `speech-01-turbo`. |
| `text` | string | Yes | Text to synthesize, up to 9,999 characters; streaming is recommended above 3,000. Supports newline paragraphs, `<#x#>` pause markers, and documented phonetic overrides; 2.8 models support vocal tags. |
| `stream` | boolean | No | Enable streaming; default `false`. |
| `stream_options` | object | No | Streaming options. |
| `stream_options.exclude_aggregated_audio` | boolean | No | Exclude the concatenated full-audio hex from the final chunk; default `false`. |
| `voice_setting` | object | No | Voice and speech settings. |
| `voice_setting.voice_id` | string | Required when object is supplied | Voice identifier. Set to an empty string when using `timbre_weights`. |
| `voice_setting.speed` | number | No | Speed 0.5–2; default 1. |
| `voice_setting.vol` | number | No | Volume greater than 0 and up to 10; default 1. |
| `voice_setting.pitch` | integer | No | Pitch -12–12; default 0. |
| `voice_setting.emotion` | string | No | `happy`, `sad`, `angry`, `fearful`, `disgusted`, `surprised`, `calm`, `fluent`, or `whisper`. |
| `voice_setting.text_normalization` | boolean | No | Deprecated; use top-level `text_normalization_mode`. |
| `voice_setting.latex_read` | boolean | No | Read LaTeX formulas; Chinese only. |
| `audio_setting` | object | No | Output audio settings. |
| `audio_setting.sample_rate` | integer | No | 8000, 16000, 22050, 24000, 32000, or 44100 Hz; default 32000. PCMU uses 8000 Hz. |
| `audio_setting.bitrate` | integer | No | MP3 bitrate: 32000, 64000, 128000, or 256000; default 128000. |
| `audio_setting.format` | string | No | `mp3`, `pcm`, `flac`, `wav`, `pcmu_raw`, `pcmu_wav`, or `opus`; default `mp3`. |
| `audio_setting.channel` | integer | No | 1 or 2 channels; default 1. |
| `audio_setting.force_cbr` | boolean | No | Use constant bitrate for streaming MP3; default `false`. |
| `pronunciation_dict.tone` | string[] | No | Pronunciation replacement rules in `source/replacement` format; supports pinyin, IPA, Japanese kana, etc. |
| `timbre_weights` | object[] | No | Up to 4 mixed voices; set `voice_id` to an empty string when used. |
| `timbre_weights[].voice_id` | string | Required per item | Voice identifier. |
| `timbre_weights[].weight` | integer | Required per item | Weight 1–100. |
| `language_boost` | string | No | Language enhancement such as `Chinese`, `English`, `Japanese`, or `auto`; see Apifox for the full enum. |
| `text_normalization_mode` | string | No | `basic` or `quality`; `quality` applies only to specified 2.6/2.8 models in non-streaming mode. |
| `voice_modify` | object | No | Voice effects; non-streaming supports MP3/WAV/FLAC, streaming supports MP3. |
| `voice_modify.pitch` / `intensity` / `timbre` | integer | No | Each ranges from -100 to 100. |
| `voice_modify.sound_effects` | string | No | `spacious_echo`, `auditorium_echo`, `lofi_telephone`, or `robotic`; choose one. |
| `subtitle_enable` | boolean | No | Generate subtitles; default `false`. |
| `subtitle_type` | string | No | `sentence`, `word`, or `word_streaming`; default `sentence`, with the latter for streaming only. |
| `output_format` | string | No | Non-streaming result form `url` or `hex`; default `hex`. URLs last 24 hours; streaming supports hex only. |
| `aigc_watermark` | boolean | No | Add an audio rhythm marker; default `false`, non-streaming only. |

## Response parameters

Apifox defines the HTTP `200` response with an empty JSON schema and lists no fields. Refer to the live response for streaming and non-streaming result structures.

[Apifox API reference](https://apifox.omnirouters.com.cn/536879043e0)
