---
name: packaging-delivery
description: Packaging and delivering a mobile game build — APK/AAB builds, signing, versioning, store readiness, honest limitation reporting. Use when producing an installable build.
---
# Packaging Delivery（打包交付）
自写规范。
## 构建
- 工具链放工作区不装系统；Gradle 受限时可用 aapt2+javac+d8+zipalign+apksigner 等效手动路线，工程文件保留。
- 资源离线打包，不依赖 CDN；包体预算先行（立绘/贴图压缩标准见 portrait/performance 技能）。
- 图标：各密度 mipmap + adaptive icon 前景/背景，Manifest 挂 icon/roundIcon，小尺寸可读不加文字。
## 版本与签名
- 包名不变保证覆盖安装与存档；versionCode 单调递增。
- Debug 签名只作测试包并明说；正式发布换正式 keystore 并离线备份，丢钥匙等于丢更新通道。
- 交付报告：包名、版本、大小、SHA256、签名类型、操作说明、已知限制。
## 上线评估（只评估不擅自发布）
- Google Play：开发者账号、AAB、正式签名、隐私政策/数据安全表；WebView 壳有最低功能拒审风险，内容量补足再上。
- App Store：Apple 账号 + Mac/Xcode，套壳审核风险更高，认真上 iOS 评估跨平台引擎迁移。
- 顺序：真机验证 → 内容扩充 → 内部测试 → 再定平台路线。
## 诚实报告
- 未真机验证的帧率/手感/适配明说；测试包不说发布版；计数与结论错了立刻更正。
