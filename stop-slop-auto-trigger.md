---
name: stop-slop-auto-trigger
description: 文本编辑任务时自动触发 stop-slop 技能
metadata: 
  node_type: memory
  type: feedback
  originSessionId: ac383d47-114c-43ae-ba9b-3ca3715b850b
---

在涉及文本编辑/撰写/润色类任务时，自动加载并使用 stop-slop 技能来消除 AI 写作中的套话和预测性模式。

**Why:** 用户明确要求以后文本编辑任务自动触发。

**How to apply:** 每当用户要求撰写、编辑、润色、精简、改写任何文本内容时，先调用 Skill 工具加载 stop-slop 技能，然后按其规则（删填充词、用主动语态、具体化、变节奏等）输出。
