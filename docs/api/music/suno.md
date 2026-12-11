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

## 请求说明

Suno 音乐生成采用异步任务方式。提交任务后，使用返回的任务 ID 轮询 `/suno/fetch/{task_id}`。另提供 `/suno/submit/lyrics` 歌词生成接口。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/537839608e0)
