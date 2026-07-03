---
name: ppt-html-preview-workflow
description: PPT制作先HTML预览样式再转pptx的工作流
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 430dac9c-f51e-49b3-8e29-3ba11a967ced
---

制作PPT时采用两阶段工作流：

**第一阶段：HTML预览**
- 先用HTML+CSS搭建每页幻灯片的布局和样式
- 浏览器打开HTML文件即可实时预览，改样式刷新即见
- 用户可直接看到配色、字体、排版、间距等视觉效果
- 确认样式符合要求后再进入第二阶段

**第二阶段：转pptx**
- 将确认好的HTML设计逐页翻译为pptxgenjs脚本
- 颜色、字号、间距等参数直接从HTML的CSS取值
- 生成最终.pptx文件

**Why:** HTML预览即时可见（浏览器刷新），避免反复生成pptx的低效循环。样式调整在HTML阶段完成，pptx只做最终转换。

**How to apply:** 以后用户提出PPT需求时，先写HTML预览文件，用户在浏览器确认样式后，再写pptxgenjs脚本生成最终文件。
