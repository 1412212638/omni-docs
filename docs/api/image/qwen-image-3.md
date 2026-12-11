---
title: Qwen Image 3.0
---

# Qwen Image 3.0

## 接口

`POST /v1/images/generations`

## 认证

`Authorization: Bearer <your-api-key>`

## 最小请求示例

```json
{
  "model": "qwen-image-3.0",
  "prompt": "A cinematic product portrait",
  "size": "1328x1328",
  "prompt_extend": true,
  "watermark": false
}
```

## 请求说明

参考示例包含 `prompt`、可选参考图 `images`、`size`、`prompt_extend` 和 `watermark`。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/532369561e0)
