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

## 请求说明

`content` 可承载文本以及受支持的音频、图片或视频参考素材。`audio_config` 用于控制输出音频参数；任务支持时可通过 `include` 请求视频或字幕等产物。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/543996493e0)
