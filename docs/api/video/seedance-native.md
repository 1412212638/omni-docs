---
title: Seedance 官方原生格式
---

# Seedance 官方原生格式

OmniRouters 视频生成官方原生格式参考。

## 认证

`Authorization: Bearer <your-api-key>`

## 创建任务

`POST /api/v3/contents/generations/tasks`

### 最小请求示例

```json
{
  "model": "doubao-seedance-2.5",
  "content": [
    {
      "type": "text",
      "text": "A bright, colorful product commercial with a fast-paced edit."
    }
  ],
  "generate_audio": true,
  "ratio": "16:9",
  "duration": 15
}
```

## 请求格式

请求使用 `model` 与 `content`。文本内容项使用 `type: "text"` 和 `text`；还可按素材类型传图片、视频或音频内容，并为素材指定角色。其他顶层选项包括 `generate_audio`、`ratio`、`duration`、`resolution`、`watermark`、`output_format` 和任务类型引导字段。

## 查询任务

`GET /api/v3/contents/generations/tasks/{task_id}`

使用创建任务响应返回的任务 ID 查询状态。

## Apifox 接口参考

- [创建任务](https://apifox.omnirouters.com.cn/531113891e0)
- [查询任务](https://apifox.omnirouters.com.cn/531113892e0)
