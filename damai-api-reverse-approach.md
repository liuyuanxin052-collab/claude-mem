---
name: damai-api-reverse-approach
description: 大麦抢票API逆向方案（终极方案C），长期目标
metadata:
  node_type: memory
  type: project
  originSessionId: 165194e8-64b8-46de-987c-844d112a0cb0
---

# 大麦抢票 — API逆向方案（方案C）

## 核心思路
跳过UI层，直接调用大麦APP的HTTPS API下单。部署在阿里云ECS上，100+并发发包。

## 当前进度 (截至 2026-06-05)

### ✅ 已完成
- **TaoApiSign.java 完整还原**: 原生 APP mtop 签名算法
  - 公式: `MD5(ecode&appSecret&MD5(appKey)&api&v&imei&imsi&MD5(data)&t)`
  - 位置: `android/taobao/windvane/extra/security/TaoApiSign.java`
- **appKey 确认**: `12574478` (阿里系通用)
- **MtopApiAdapter.java 分析**: appSecret 在签名前临时加入参数，签名后移除
- **H5 API 引擎完成**: `damai_h5_engine.py` (482行) — 签名已验证可用
  - H5 签名公式: `MD5(token&timestamp&appKey&data)`
- **Frida Gadget 注入 APK 完成**:
  - `StubApplication.smali` 的 `<clinit>` 注入 `System.loadLibrary("frida-gadget")`
  - APK 构建→对齐→签名→安装 全流程可用
  - 工具链: `apktool_2.11.0.jar` + `ZipAlign2.java` + `jarsigner`

### ⏳ 当前状态
- Frida Gadget **成功加载**并监听 TCP 27042 (listen 模式)
- ADB 端口转发已配置: `adb forward tcp:27042 tcp:27042`
- **阻塞点**: 需要 Frida CLI/客户端连接 gadget 提取 appSecret
  - Windows Store Python 不可用 (Git Bash 权限问题)
  - npm frida 包需要从 GitHub 下载预编译二进制 (被墙/超时)
  - 尝试方案: PyPI 清华镜像安装 frida Python wheel

### 📋 下一步 (下次继续)
1. 安装 frida-tools (PyPI 清华镜像 / 或下载离线 wheel)
2. 运行 `frida -H 127.0.0.1:27042 cn.damai -l frida_extract.js`
3. 提取 `appSecret` 值
4. 将 appSecret 填入 `damai_sign.py`
5. 构建原生 APP API 引擎 (`damai_native_engine.py`)
6. 测试 `mtop.damai.wireless.trade.build` 和 `trade.create`
7. 全自动下单流程整合

### 关键文件位置
| 文件 | 路径 |
|------|------|
| damai_h5_engine.py | `C:\Users\ASUS\Desktop\damai_ticket\damai_h5_engine.py` |
| damai_sign.py | `C:\Users\ASUS\Desktop\damai_ticket\damai_sign.py` |
| frida_extract.js | `C:\Users\ASUS\Desktop\damai_ticket\frida_extract.js` |
| frida_extract_auto.js | `C:\Users\ASUS\Desktop\damai_ticket\frida_extract_auto.js` |
| apktool | `C:\temp\apktool.jar` |
| ZipAlign2.java | `C:\temp\ZipAlign2.java` |
| Smali 源码 | `C:\temp\damai_smali\` |
| 已安装APK | cn.damai (listen模式, Frida注入版) |
| Debug keystore | `C:\temp\debug.keystore` (password: android) |

### 构建命令备忘
```bash
# 修改 smali 后重建 APK:
cd /c/temp
java -jar apktool.jar b damai_smali -o damai_x.apk
java ZipAlign2 damai_x.apk damai_x_aligned.apk
jarsigner -sigalg SHA256withRSA -digestalg SHA-256 -keystore debug.keystore -storepass android -keypass android damai_x_aligned.apk debug
adb install -r damai_x_aligned.apk

# 启动 + 端口转发:
adb forward tcp:27042 tcp:27042
adb shell monkey -p cn.damai 1
```

### appKey/appSecret 来源
- appKey: `12574478` (硬编码，全阿里系共用)
- appSecret: 运行时通过 `WVAppParams` → `GlobalConfig.initParams()` 从服务端下发
- SecurityManager 有两条路径: native (`SecretUtil.getSign()` in libalisecuritysdk.so) 和 Java fallback (`TaoApiSign.getSign()`)
- 提取需要 Frida hook TaoApiSign.getSign() 捕获参数中的 appSecret

## 法律说明
API逆向社会工程处于DMCA反规避条款的灰色区域，仅限个人学习研究使用。

## 相关
- [[damai-ticket-project]] — 主项目
- 大麦APP包名: `cn.damai`
- 大麦mtop网关: `mtop.damai.wireless.*`
