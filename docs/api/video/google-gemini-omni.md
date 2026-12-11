---
title: Google Gemini Omni 官方原生格式
---

# Google Gemini Omni 官方原生格式

OmniRouters 视频生成官方原生格式参考。

## 认证

`Authorization: Bearer <your-api-key>`

## 创建任务

`POST /v1beta/models/interactions`

### 最小请求示例

```json
{
  "model": "gemini-omni-1.2-flash",
  "input": "Generate a video introducing the Forbidden City.",
  "generation_config": {
    "video_config": { "task": "text_to_video" }
  },
  "response_format": {
    "type": "video",
    "aspect_ratio": "16:9"
  },
  "background": true
}
```

## 请求格式

这是 Interactions 风格接口。顶层字段包括 `model`、`input`、`generation_config`、`response_format` 和 `background`。文生视频可将 `input` 设为文本；多模态或多轮交互可使用结构化输入。

## 查询任务

`GET /v1beta/models/interactions/{id}`

使用创建任务响应返回的任务 ID 查询状态。

## Apifox 接口参考

- [创建任务](https://apifox.omnirouters.com.cn/535221175e0)
- [查询任务](https://apifox.omnirouters.com.cn/535221178e0)
