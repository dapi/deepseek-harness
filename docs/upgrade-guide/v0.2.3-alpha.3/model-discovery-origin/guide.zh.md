---
kind: upgrade-guide
description: "模型发现拒绝重定向，并将已存凭据限制在配置的 origin。"
---

# 模型发现端点变更

[English](guide.md) | 中文

## 变更

模型发现拒绝 HTTP 重定向，也不会将路由的已存密钥或标头发送到其他 origin。此前发现过程会跟随重定向，并对草稿端点使用已存凭据。

## 迁移

1. 在 `cordis.patch.yml` 中将路由的 `baseURL` 设为最终端点，并移除模型列表路由的重定向。
2. 在 Models 页面获取可用模型，确认提供方返回列表。若端点需要新密钥，请在该页面输入。
