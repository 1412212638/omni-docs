---
title: Doubao SeedAudio 1.5
---

# Doubao SeedAudio 1.5

## 接口

`POST /api/v3/contents/generations`

## 认证

`Authorization: Bearer <your-api-key>`

## 最小请求示例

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

## 请求体参数

### 顶层字段

| 字段 | 类型 | 必填 | 默认值/约束 | 说明 |
| --- | --- | --- | --- | --- |
| `model` | string | 是 | 示例 `doubao-seed-audio-1.5` | 模型 ID。 |
| `content` | array | 是 | 1–8 项；请求体不超过 128 MB | 输入内容。文生音频、参考生音频、分轨、视频翻配四类任务互斥。 |
| `audio_config` | object | 否 | 子项默认值见下表 | 输出音频参数；翻配和分轨仅支持 `sample_rate`。 |
| `dubbing_config` | object | 翻配时必填 | 仅用于 `dubbing_video` | 视频翻配配置。 |
| `include` | string[] | 否 | 无 | 附加产物：`video_url`、`subtitles.srt`、`subtitles.jsonl`、`subtitles_source.srt`、`subtitles_source.jsonl`，具体支持项取决于任务类型。 |
| `output_format` | string | 否 | `wav` | `wav`、`mp3`、`pcm`、`ogg_opus`；OGG Opus 仅支持 48 kHz。 |
| `watermark` | boolean | 否 | `false` | 是否在音频末尾添加节奏标识。 |

### `content[]` 内容对象

| `type` | 必需字段 | 字段说明 |
| --- | --- | --- |
| `text` | `type`、`text` | 文本提示词；每次最多一项，最长 10,000 字符（超长截断）。文生音频、参考生音频、分轨必填；翻配不支持。 |
| `audio_url` | `type`、`role`、`audio_url.url` | `role` 为 `reference_audio` 或 `separate_audio`。地址支持 HTTP(S)、base64、`speaker://`、`file://`。参考音频每段 2–30 秒，最多 6 段且总长不超过 180 秒；分轨只允许 1 段，2–360 秒。 |
| `image_url` | `type`、`role`、`image_url.url` | `role` 固定为 `reference_image`。支持 HTTP(S) 或 base64；格式 jpeg/png/webp/bmp/tiff/gif/heic/heif；最多 1 张，不能与音频或视频同时传入。 |
| `video_url` | `type`、`role`、`video_url.url` | `role` 为 `reference_video` 或 `dubbing_video`。支持 HTTP(S) 或授权 TOS 地址；媒体须满足 Apifox 规定的格式、时长、分辨率、帧率及大小约束。 |

### 音频与翻配配置

| 字段 | 类型 | 约束/说明 |
| --- | --- | --- |
| `audio_config.loudness_rate` | integer | -50–100，默认 0；翻配和分轨不支持。 |
| `audio_config.pitch_rate` | integer | -12–12，默认 0；翻配和分轨不支持。 |
| `audio_config.sample_rate` | integer | 8000、16000、24000、32000、44100、48000 Hz；WAV/MP3/PCM 默认 44100，OGG Opus 固定 48000。 |
| `audio_config.speech_rate` | integer | -50–100，默认 0；翻配和分轨不支持。 |
| `dubbing_config.target_language` | string | 必填；支持 zh、en、ja、ko、de、fr、pt-BR 等语言代码，完整枚举见 Apifox。 |
| `dubbing_config.custom_subtitle` | object | 外部 SRT 字幕配置，含 `format`（固定 `srt`）和字幕文件 `url`；与 `glossaries` 互斥。 |
| `dubbing_config.dialogue_enhancement` | string | `off`、`low`、`medium`、`high`；默认 `off`。 |
| `dubbing_config.glossaries` | object[] | 最多 20 项；与 `custom_subtitle` 互斥。每项 `source` 必填，`target` 指定译法。 |

## 返回参数

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 本次请求 ID。 |
| `model` | string | 实际使用的模型版本。 |
| `created` | integer | 创建时间，Unix 秒级时间戳。 |
| `audio_config` | object | 实际生效的音量、音调、采样率和语速。 |
| `content.audios` | object[] | 音频产物列表，含 `url`；分轨结果可能还含 `description`、`type`。下载链接有效期 24 小时，最多下载 100 次。 |
| `content.subtitles` | object[] | 按 `include` 返回的字幕文件，包含 `format` 和 `url`。 |
| `content.subtitles_source` | object[] | 视频翻配任务的输入原声字幕文件。 |
| `content.video_url` | string | 请求包含 `video_url` 时返回的视频文件地址。 |
| `dubbing_config` | object | 实际生效的翻译语言配置。 |
| `output_format` | string | 实际输出格式。 |
| `usage.duration_ms` | integer | 原始输出音频时长（毫秒），作为计费用量依据。 |
| `usage.final_duration_ms` | integer | 后处理后的音频时长（毫秒）。 |
| `error` | object | 请求级错误信息，包含 `code` 和 `message`；成功时不返回。 |

[Apifox 接口参考](https://apifox.omnirouters.com.cn/543996493e0)
