---
name: damai-no-fixed-price
description: 大麦抢票系统不应硬编码固定票价，除非用户明确指定具体票价
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 99260086-6394-481b-be35-415e1879fa93
---

票价不要局限单一价位（如1280）。除非用户明确指定具体票价，否则设计上应保持票价灵活可变。

**Why:** 不同演出票价档位不同，硬编码会导致需要反复修改配置和重新采集模板。

**How to apply:**
- 模板命名保持通用，OCR 文字匹配本身已支持任意票价
- config.json 中 price_tier 作为可配置参数即可
- 采集模板时不要默认填入具体票价
- 除非用户说"我要抢1280的票"，否则不要假设票价
