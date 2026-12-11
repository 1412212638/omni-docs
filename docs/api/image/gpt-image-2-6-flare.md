---
title: GPT Image 2.6 Flare 图像生成
---

# GPT Image 2.6 Flare 图像生成

使用 `gpt-image-2.6-flare` 根据文本提示词生成图片。

## 接口

`POST /v1/images/generations`

## 最小请求示例

```bash
curl https://omnirouters.com/v1/images/generations \
  -H "Authorization: Bearer $OMNIROUTERS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2.6-flare",
    "prompt": "A wildflower in a glass vase on a sunny windowsill"
  }'
```

## 请求体

仅 `model` 和 `prompt` 为必填字段。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `model` | `string` | 固定为 `gpt-image-2.6-flare`。 |
| `prompt` | `string` | 图片的文本描述，最多 32,000 字符。 |
| `n` | `integer` | 生成数量，1–10，默认 1。SVG 必须为 1；GIF 计入请求的总像素预算。 |
| `size` | `string` | 默认 `auto`，也可使用 `宽x高`。宽高均须为 16 的倍数，宽高比在 1:3 至 3:1 之间；支持 `3840x2160` 和 `2160x3840`。GIF 中表示单帧尺寸。 |
| `quality` | `string` | 可选 `low`、`medium`、`high`、`xhigh`、`max`。SVG 中控制参考图质量。 |
| `complexity` | `string` | 画面规划复杂度：`low`、`medium`、`high`，默认 `high`。 |
| `background` | `string` | 可选 `transparent`、`opaque`、`auto`，默认 `auto`。透明背景仅支持 PNG 和 WebP。 |
| `moderation` | `string` | 可选 `low`（较宽松）或 `auto`（默认审核）。 |
| `output_format` | `string` | 可选 `png`、`jpeg`、`webp`、`gif`、`svg`，默认 `png`。 |
| `output_compression` | `integer` | 压缩强度 0–100，默认 100。仅支持 JPEG 和 WebP。 |
| `svg` | `object` | 仅在 SVG 输出时使用，必须提供 `svg.model`。 |
| `svg.model` | `string` | 用于编写 SVG 的 GPT 文本模型，须已上架且当前 API Key 有调用权限。 |
| `svg.reasoning.effort` | `string` | 可选 `none`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`。 |
| `frame_count` | `integer` | 仅 GIF：2–16 帧，默认 9。 |
| `frame_duration_ms` | `integer` | 仅 GIF：每帧 20–2,000 毫秒，默认 200，四舍五入到最接近的 10 毫秒。 |

GIF 不支持流式返回、`partial_images` 或自定义 `output_compression`。

## 返回参数

接口参考列出的成功响应为 HTTP `200`，响应体为 JSON 对象，暂未定义具体字段。

[Apifox 接口参考](https://apifox.omnirouters.com.cn/537807585e0)
