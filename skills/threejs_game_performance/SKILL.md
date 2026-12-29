---
name: threejs-game-performance
description: Three.js/WebGL mobile game performance — draw calls, instancing, object pools, frame-time adaptive quality, texture and geometry budgets. Use when building or optimizing a browser/WebView 3D game for phones.
---
# Three.js Game Performance (self-written, 2026-12-29)
自写规范，无第三方代码。背景：全网扫 GitHub 游戏 skills 后，候选仓库克隆未通过执行风险检查，未复制安装第三方脚本；以公开工程常识自写。
## 预算（中端安卓 WebView）
- 静态场景 draw call < 40：建筑/道路/路灯 InstancedMesh 合并，辉光用单个 Points/Sprite 批。
- 动态角色每人 mesh < 60，共享几何与材质；敌人同模板克隆材质。
- 粒子对象池 + 上限（≤220），超限丢最旧；投射物/灵团共享几何材质。
- 纹理：程序生成或 ≤512px，立绘 JPG quality 70-75、480px 宽，单张 ≤40KB。
- 每帧零分配：复用临时 Vector3/Quaternion，不在 loop 里 new 数组/对象。
## 自适应画质
- 以帧时间 EMA 判定：>1.35×预算降档，<0.78×预算持续 3s 升档；只改像素比/粒子数/雾距/辉光，不重建场景。
- 五档：省电/流畅/均衡/高清/极致；发热（持续低帧或 25 分钟）锁降档；低电量省电。
- HUD/小地图节流 10Hz，环境文本 4Hz；远距敌人动画降频，>70m 只更新位置。
## 检查清单
- 碰撞空间网格分区；缓存场景引用，禁止每帧 getObjectByName。
- 关 stencil、high-performance GPU 偏好、无阴影贴图时用假阴影/辉光。
- 真机验证帧时间而非只看 fps 计数。
