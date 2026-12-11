---
title: MiniMax Music 2.0
---

# MiniMax Music 2.0

## 接口

`POST /v1/chat/completions`

## 认证

`Authorization: Bearer <your-api-key>`

## 最小请求示例

```json
{
  "model": "minimaxmusic-2.0",
  "messages": [{ "role": "user", "content": "Create a joyful song." }],
  "metadata": { "lyrics": "The ocean is full of water..." }
}
```

## 请求说明

MiniMax Music 2.0 使用 Chat Completions 风格请求。提示词放在 `messages` 中，可通过 `metadata.lyrics` 提供歌词。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/532306186e0)
