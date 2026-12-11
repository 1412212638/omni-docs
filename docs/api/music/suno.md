---
title: Suno
---

# Suno

## 接口

`POST /suno/submit/music`

## 认证

`Authorization: Bearer <your-api-key>`

## 最小请求示例

```json
{
  "prompt": "An upbeat Chinese pop song about a dancing cat",
  "mv": "chirp-hawk",
  "title": "Cat Dance",
  "tags": "romantic raga"
}
```

## 音乐生成请求体参数

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `prompt` | string | 否（示例提供） | 无 | 创作提示词，可包含歌词；最多 5,000 字符。 |
| `title` | string | 否 | 无 | 音乐标题。 |
| `tags` | string | 否 | 无 | 风格标签，使用英文逗号分隔；最多 1,000 字符。 |
| `generation_type` | string | 否 | `TEXT` | 生成类型。 |
| `negative_tags` | string | 否 | 空字符串 | 不希望出现的风格；最多 1,000 字符。 |
| `mv` | string | 否 | `chirp-hawk` | 模型版本：`chirp-hawk`、`chirp-hawk-wild`、`chirp-goose`。 |
| `task_id` | string | 否 | 无 | 续写所依据的前序任务 ID。 |
| `continue_at` | number | 否 | 无 | 续写起始时间（秒），最小值为 0。 |
| `continue_clip_id` | string | 否 | 无 | 需要续写的歌曲/片段 ID。 |
| `task` | string | 否 | `extend` | 任务类型；文档列出的取值为 `extend`。 |

Apifox 没有标记字段为必填；示例包含 `prompt`。生成任务为异步任务，可用返回的 `task_id` 查询。

## 歌词生成接口

`POST /suno/submit/lyrics` 的请求示例仅列出 `prompt`（string），Apifox 未给出完整 Schema 或字段约束。

## 查询任务

`GET /suno/fetch/{task_id}`，路径参数 `task_id`（string）必填。查询接口的成功响应 Schema 在 Apifox 中为空对象，未列明状态及产物字段。

## 返回参数

创建与查询接口均仅定义 HTTP `200` 的空 JSON Schema。Apifox 未列出任务 ID、状态及音频 URL 的字段结构；请以实际响应为准。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/537839608e0)
