---
title: Seedream 5.0 Pro
---

# Seedream 5.0 Pro

## 接口

`POST /v1/images/generations`

## 认证

`Authorization: Bearer <your-api-key>`

## 最小请求示例

```json
{
  "model": "doubao-seedream-5.0-pro",
  "prompt": "A premium technology product advertisement",
  "size": "2K",
  "n": 1,
  "response_format": "url",
  "watermark": false,
  "output_format": "png"
}
```

## 请求说明

示例除必需的模型和提示词外，还使用 `size`、`n`、`response_format`、`watermark` 和 `output_format`。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/532369565e0)
