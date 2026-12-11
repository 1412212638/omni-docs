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

## 请求体参数

Apifox 当前为该接口提供示例，但未声明请求字段 Schema，因此以下是示例字段说明，不代表完整字段约束。

| 字段 | 类型 | 必填 | 示例值/说明 |
| --- | --- | --- | --- |
| `model` | string | 示例提供 | `qwen-image-3.0`。 |
| `prompt` | string | 示例提供 | 图片生成或编辑的文本指令。 |
| `images` | string[] | 可选 | 参考图片 URL 数组；示例用于图像编辑。 |
| `size` | string | 可选 | 示例值 `1328x1328`。 |
| `prompt_extend` | boolean | 可选 | 是否扩展提示词；示例为 `true`。 |
| `watermark` | boolean | 可选 | 是否添加水印；示例为 `false`。 |

## 返回参数

Apifox 仅提供 HTTP `200` 空 JSON Schema，未列出响应字段。

## 返回参数

成功响应在接口文档中标注为 HTTP `200` JSON 对象；完整响应结构请查看 Apifox 接口参考。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/532369561e0)
