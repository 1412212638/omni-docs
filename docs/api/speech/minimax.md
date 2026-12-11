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

## 请求说明

设置 `model` 和 `text`，通过 `voice_setting` 配置音色，通过 `audio_setting` 配置输出音频。非流式可选 `url` 或 `hex`；流式输出使用 `hex`。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/536879043e0)
