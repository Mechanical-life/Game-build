---
name: multi-device-adaptation
description: Multi-device adaptation for mobile games — notch/cutout safe areas, foldables and tablets, touch layout, quality tiers by GPU, thermal and battery degradation. Use when shipping to many Android devices.
---
# Multi-Device Adaptation（多设备适配）
自写规范，源于《灵域》0.2.0 多设备迭代。
## 布局
- 刘海/挖孔：原生 cutout 延伸 + 游戏内 safe-area 内边距，血条/摇杆/技能键自动避让。
- 折叠屏/平板：resizeableActivity、屏幕变化全接管不重建、大屏 UI 放大；小屏/矮屏压缩选人布局，面板可滚动不裁切。
- 选人卡立绘：object-fit 必须保证全身可见（contain 或按高度验算），截图自查头到鞋；cover 裁切是半身 bug 的常见根源。
- 按钮大小三档可调，本机保存设置。
## 画质档位
- 五档：省电/流畅/均衡/高清/极致（像素比 0.75–2.5、粒子数、雾距、辉光、特效缩放）。
- 起始档按设备内存/核心数/屏幕像素预判；帧时间 EMA 自动升降档，只改参数不重建场景。
- 发热控制：持续低帧或游玩 25 分钟锁降档不回升；电量 <20% 未充电自动省电。
- 帧率上限可选 30/60/90/120；HUD 显示实时帧时间 ms。
