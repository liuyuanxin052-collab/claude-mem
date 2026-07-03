---
name: file-storage-preference
description: 项目文件统一保存在E盘，C盘仅放系统/配置，桌面仅保留快捷方式
metadata: 
  node_type: memory
  type: user
  originSessionId: 91ce4b95-b30e-420a-8110-42342b723021
---

所有新建项目的文件和资料统一保存在 **E 盘**（`E:/`），非必要不保存在 C 盘。

- 创建新项目前，先在 E 盘建立项目专用文件夹
- 主体文件及专用文件夹保存在 E 盘
- 桌面仅保留快捷方式，不存放实际项目文件
- Claude Code 的配置文件（`~/.claude/`）仍放在 C 盘默认位置

**Why:** 用户希望保持 C 盘整洁、节省系统盘空间，项目文件集中管理在 E 盘。
**How to apply:** 每次创建/下载项目文件时，默认使用 `E:/` 路径；如果用户未指定路径，优先选 E 盘而非 C 盘或桌面。
