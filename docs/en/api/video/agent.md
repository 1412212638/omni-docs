---
title: Agent Video API
---

# Agent Video API

Native-format video API reference for OmniRouters.

## Authentication

`Authorization: Bearer <your-api-key>`

## Create task

`POST /v1/videos`

## Request format

Agent video products share `POST /v1/videos`, but the request body depends on the selected model; there is no single shared native schema. Models include `agent-mv-1.0`, `agent-mv-2.0`, `agent-explain-comic-1.0`, `agent-short-play-1.0`, `agent-general-film-1.0`, `agent-video-replicate-1.0`, `agent-ecommerce-ad-1.0`, and `agent-drama-ad-1.0`. The example shows MV 1.0; choose fields for the specific model.

## Task types

| Model / task | Reference |
| --- | --- |
| `Agent MV 1.0` | [Create API](https://apifox.omnirouters.com.cn/546640177e0) |
| `Agent MV 2.0` | [Create API](https://apifox.omnirouters.com.cn/546640181e0) |
| `Agent explain-comic` | [Create API](https://apifox.omnirouters.com.cn/546640183e0) |
| `Agent short-play` | [Create API](https://apifox.omnirouters.com.cn/546640191e0) |
| `Agent general-film` | [Create API](https://apifox.omnirouters.com.cn/546716693e0) |
| `Agent video-replicate` | [Create API](https://apifox.omnirouters.com.cn/546713352e0) |
| `Agent ecommerce-ad` | [Create API](https://apifox.omnirouters.com.cn/546775679e0) |
| `Agent drama-ad` | [Create API](https://apifox.omnirouters.com.cn/546779261e0) |
