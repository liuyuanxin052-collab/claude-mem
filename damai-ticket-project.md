---
name: damai-ticket-project
description: 大麦抢票脚本项目完整上下文，含桌面Web版/ADB v2手机版/云服务器部署方案
metadata: 
  node_type: memory
  type: project
  originSessionId: 99260086-6394-481b-be35-415e1879fa93
---

# 大麦抢票项目

## 项目位置
`C:\Users\ASUS\Desktop\damai_ticket\`

## 当前状态 (2026-06-04)

### 所有组件就绪
- OpenCV ✅ | Tesseract ✅ (chi_sim中文包) | ADB ✅ (GlideX自带) | Python依赖 ✅
- 手机已通过 USB 连接，分辨率 1440x3120
- chi_sim.traineddata 已下载到项目 `tessdata/` 目录
- ADB 路径: `C:\Program Files\ASUS\GlideX\adb.exe`
- Tesseract 路径: `C:\Program Files\Tesseract-OCR\tesseract.exe`

### 已完成引擎改进 (2026-06-04)
- Tesseract 路径自动检测（多个常见位置）
- ADB 路径自动检测（多个常见位置）
- Tessdata 多路径配置（项目自带 + 系统）
- OCR 双语言 (chi_sim+eng)
- `check_setup()` 函数供 server.py `/api/check` 调用
- fallback 坐标已适配实际分辨率 1440x3120
- 所有 Unicode/emoji 改为 ASCII 避免 GBK 编码问题

### 当前阶段：方案A — 轻量优化 v4 (2026-06-05)
- 设计文档：`docs/superpowers/specs/2026-06-05-sniper-v4-optimization-design.md`
- 实施计划：`docs/superpowers/plans/2026-06-05-sniper-v4.md`
- Skill 已更新：`.claude/skills/damai-ticket-grabber/SKILL.md`
- 6大优化模块：NTP时钟校准 + DNS预解析 + TCP/TLS预连接 + 多坐标并发 + 网络延迟探测补偿 + 进程清理
- 精度目标：±500ms → ±5ms

### 已完成实施 (2026-06-05)
1. ✅ **sniper_v4.sh** — PC触发式毫秒级精准狙击手（`scripts/sniper_v4.sh`）
   - 不再依赖手机端毫秒时钟（busybox不支持%3N）
   - 改用 PC 精确计时 + ADB touch fire_now 文件触发
   - 自旋检测 <1ms + 多坐标并发连点 + trap 清理子进程
2. ✅ **prepare.sh** — 预热脚本（`scripts/prepare.sh`）
   - 进程清理（微信/QQ/抖音/微博）+ DNS预解析
3. ✅ **damai_sniper.py** — 新增 `--mode v4` 支持
   - v4时间线编排：T-60s预热 → T-30s写时间戳 → T-5s RTT探测 → T-3s TCP预连 → T-2s启动sniper → T-0s触发
4. ✅ **damai_monitor.py** — 监控面板显示v4优化步骤（Clean/NTP/DNS/RTT/TCP/FIRE）
5. ✅ 全语法检查通过

### 使用方式
```bash
python damai_sniper.py timed 17 17 0 --mode v4
```

### 长期方案（已记录）
- 方案B：阿里云服务器方案（待购买）
- 方案C：API逆向方案 → [[damai-api-reverse-approach]]
