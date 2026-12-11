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

## 请求体参数

Apifox 当前仅提供请求示例，未发布该接口的完整 JSON Schema。下表区分示例可确认的字段与未定义项。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `model` | string | 示例包含 | 示例值 `minimaxmusic-2.0`。 |
| `messages` | array | 示例包含 | Chat Completions 风格消息数组。 |
| `messages[].role` | string | 示例包含 | 示例固定为 `user`。 |
| `messages[].content` | string | 示例包含 | 音乐生成提示词。 |
| `metadata` | object | 可选 | 示例中用于传递歌词。 |
| `metadata.lyrics` | string | 可选 | 歌词文本。 |

## 返回参数

Apifox 仅定义 HTTP `200` 的空 JSON Schema，未列出响应字段。请以实时响应为准。成功响应通常应按接口返回结构读取，本文不推测未公开字段。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/532306186e0)
