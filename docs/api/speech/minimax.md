---
title: MiniMax Speech Synthesis (Native)
---

# MiniMax Speech Synthesis (Native)

## 接口

`POST /v1/t2a_v2`

## 认证

`Authorization: Bearer <your-api-key>`

## 最小请求示例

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

## 请求体参数

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `model` | string | 是 | 模型版本：`speech-2.8-hd`、`speech-2.8-turbo`、`speech-2.6-hd`、`speech-2.6-turbo`、`speech-02-hd`、`speech-02-turbo`、`speech-01-hd`、`speech-01-turbo`。 |
| `text` | string | 是 | 合成文本，最多 9,999 字符；超过 3,000 字符建议流式。支持换行分段、`<#x#>` 停顿标记及文档注明的拼音/IPA 覆盖规则；2.8 系列支持语气词标签。 |
| `stream` | boolean | 否 | 是否流式，默认 `false`。 |
| `stream_options` | object | 否 | 流式选项。 |
| `stream_options.exclude_aggregated_audio` | boolean | 否 | 是否排除最后分片中拼接后的完整音频 hex；默认 `false`。 |
| `voice_setting` | object | 否 | 音色及语音参数。 |
| `voice_setting.voice_id` | string | 是（对象提供时） | 音色编号。混合音色时设为空字符串并配置 `timbre_weights`。 |
| `voice_setting.speed` | number | 否 | 语速 0.5–2，默认 1。 |
| `voice_setting.vol` | number | 否 | 音量，大于 0 且不超过 10，默认 1。 |
| `voice_setting.pitch` | integer | 否 | 音调 -12–12，默认 0。 |
| `voice_setting.emotion` | string | 否 | `happy`、`sad`、`angry`、`fearful`、`disgusted`、`surprised`、`calm`、`fluent`、`whisper`。 |
| `voice_setting.text_normalization` | boolean | 否 | 已废弃；建议用顶层 `text_normalization_mode`。 |
| `voice_setting.latex_read` | boolean | 否 | 是否朗读 LaTeX 公式；仅中文。 |
| `audio_setting` | object | 否 | 输出音频配置。 |
| `audio_setting.sample_rate` | integer | 否 | 8000、16000、22050、24000、32000、44100 Hz；默认 32000。PCMU 使用 8000 Hz。 |
| `audio_setting.bitrate` | integer | 否 | MP3 比特率：32000、64000、128000、256000；默认 128000。 |
| `audio_setting.format` | string | 否 | `mp3`、`pcm`、`flac`、`wav`、`pcmu_raw`、`pcmu_wav`、`opus`；默认 `mp3`。 |
| `audio_setting.channel` | integer | 否 | 声道数 1 或 2，默认 1。 |
| `audio_setting.force_cbr` | boolean | 否 | 流式 MP3 是否使用恒定比特率，默认 `false`。 |
| `pronunciation_dict.tone` | string[] | 否 | 发音替换规则数组，格式为 `原文/替换内容`，支持拼音、IPA、日语假名等。 |
| `timbre_weights` | object[] | 否 | 混合音色，最多 4 项；使用时 `voice_id` 设为空字符串。 |
| `timbre_weights[].voice_id` | string | 是（每项） | 音色编号。 |
| `timbre_weights[].weight` | integer | 是（每项） | 权重 1–100。 |
| `language_boost` | string | 否 | 语种增强，如 `Chinese`、`English`、`Japanese`、`auto`；完整枚举见 Apifox。 |
| `text_normalization_mode` | string | 否 | `basic` 或 `quality`；`quality` 仅特定 2.6/2.8 模型非流式生效。 |
| `voice_modify` | object | 否 | 声音效果器；非流式支持 MP3/WAV/FLAC，流式支持 MP3。 |
| `voice_modify.pitch` / `intensity` / `timbre` | integer | 否 | 各自范围 -100–100。 |
| `voice_modify.sound_effects` | string | 否 | `spacious_echo`、`auditorium_echo`、`lofi_telephone`、`robotic`，单次选一种。 |
| `subtitle_enable` | boolean | 否 | 是否生成字幕，默认 `false`。 |
| `subtitle_type` | string | 否 | `sentence`、`word`、`word_streaming`；默认 `sentence`，后者仅流式有效。 |
| `output_format` | string | 否 | 非流式返回形式 `url` 或 `hex`；默认 `hex`。URL 有效期 24 小时；流式仅支持 hex。 |
| `aigc_watermark` | boolean | 否 | 是否添加音频节奏标识；默认 `false`，仅非流式生效。 |

## 返回参数

Apifox 将 HTTP `200` 响应定义为空 JSON Schema，未列出返回字段；流式和非流式结果结构请以实时接口响应为准。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/536879043e0)
