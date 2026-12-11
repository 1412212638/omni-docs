---
title: Agent 视频 API
---

# Agent 视频 API

OmniRouters 视频生成官方原生格式参考。

## 认证

`Authorization: Bearer <your-api-key>`

## 创建任务

`POST /v1/videos`

## 请求格式

Agent 各类成片共用 `POST /v1/videos`，但请求体取决于具体模型，不是统一的原生 schema。常见模型包括 `agent-mv-1.0`、`agent-mv-2.0`、`agent-explain-comic-1.0`、`agent-short-play-1.0`、`agent-general-film-1.0`、`agent-video-replicate-1.0`、`agent-ecommerce-ad-1.0` 和 `agent-drama-ad-1.0`。示例展示 MV 1.0；请按具体模型选择对应字段。

## 任务类型

| 模型 / 任务 | 接口参考 |
| --- | --- |
| `Agent MV 1.0` | [创建接口](https://apifox.omnirouters.com.cn/546640177e0) |
| `Agent MV 2.0` | [创建接口](https://apifox.omnirouters.com.cn/546640181e0) |
| `Agent explain-comic` | [创建接口](https://apifox.omnirouters.com.cn/546640183e0) |
| `Agent short-play` | [创建接口](https://apifox.omnirouters.com.cn/546640191e0) |
| `Agent general-film` | [创建接口](https://apifox.omnirouters.com.cn/546716693e0) |
| `Agent video-replicate` | [创建接口](https://apifox.omnirouters.com.cn/546713352e0) |
| `Agent ecommerce-ad` | [创建接口](https://apifox.omnirouters.com.cn/546775679e0) |
| `Agent drama-ad` | [创建接口](https://apifox.omnirouters.com.cn/546779261e0) |
