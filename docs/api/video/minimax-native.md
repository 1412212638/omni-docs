---
title: MiniMax 官方原生格式
---

# MiniMax 官方原生格式

OmniRouters 视频生成官方原生格式参考。

## 认证

`Authorization: Bearer <your-api-key>`

## 创建任务

`POST /v2/video_generation`

### 最小请求示例

```json
{
  "model": "minimax-h3",
  "content": [
    { "type": "text", "text": "A cat running across a meadow" }
  ],
  "duration": 5,
  "resolution": "768P",
  "ratio": "16:9"
}
```

## 请求格式

请求使用 `content` 数组承载文本及多模态素材。模型示例为 `minimax-h3`；分辨率字段示例为 `768P`，画幅字段为 `ratio`。可选字段还包括提示词扩展模式等，请按模型可用字段配置。

## 查询任务

`GET /v2/video_generation/{task_id}`

使用创建任务响应返回的任务 ID 查询状态。

## Apifox 接口参考

- [创建任务](https://apifox.omnirouters.com.cn/536691483e0)
- [查询任务](https://apifox.omnirouters.com.cn/536691492e0)
