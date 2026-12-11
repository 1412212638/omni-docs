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

## 请求体参数

Apifox 当前为该接口提供请求示例，但未声明字段 Schema；字段必填性与有效范围未在该文档定义。

| 字段 | 类型 | 示例值/说明 |
| --- | --- | --- |
| `model` | string | `doubao-seedream-5.0-pro`。 |
| `prompt` | string | 图像生成提示词。 |
| `size` | string | 示例值 `2K`。 |
| `n` | integer | 生成数量，示例值 `1`。 |
| `response_format` | string | 示例值 `url`。 |
| `watermark` | boolean | 是否添加水印，示例为 `false`。 |
| `output_format` | string | 输出格式，示例值 `png`。 |

## 返回参数

Apifox 仅提供 HTTP `200` 空 JSON Schema，未列出响应字段。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/532369565e0)
