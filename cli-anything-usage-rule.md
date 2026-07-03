---
name: cli-anything-usage-rule
description: CLI-Anything使用规则：每次可用的项目任务前必须询问用户是否启用，并说明预期效果
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 82fce932-ace3-493c-ba57-793ec6a82d88
---

# CLI-Anything 使用规则

在执行任何**可以使用 CLI-Anything** 的项目任务之前，必须：

1. **主动询问用户**是否要启用 CLI-Anything
2. **说明使用后的预期效果**（如：视觉反馈、自动迭代、渲染预览等）
3. **等待用户确认**后再决定是否启用

不自动启用，不跳过询问。

**Why:** 用户希望保持对 CLI-Anything 使用权的控制，不想在不需要时自动触发，同时希望在每次使用前了解它能带来什么具体收益。

**How to apply:** 在涉及 Blender/GIMP/FreeCAD/Shotcut/Draw.io/Audacity 等 CLI-Anything 覆盖的软件操作前，先简要说明"如果启用 CLI-Anything 可以做 X"，询问用户是否启用，得到确认后再通过 Bash 执行对应 CLI 命令。
