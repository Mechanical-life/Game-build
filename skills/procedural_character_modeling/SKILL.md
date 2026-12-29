---
name: procedural-character-modeling
description: Build human-looking low-poly characters from Three.js primitives — proportions, face features, hair, outfit layers, hands/feet, silhouette per class and gender, within mobile mesh budgets. Use when a procedural character looks like blocks/not human.
---
# Procedural Character Modeling (self-written, 2026-12-29)
自写规范，无第三方代码。
## 像人的关键（按重要性）
1. 头身比：总高约 7 头身（游戏可 6-6.5），头半径≈总高/13；颈短而有，肩宽≈2 头宽（女 1.7、壮汉 2.4）。
2. 脸：眼白+虹膜+高光、眉毛、鼻（小锥/楔）、嘴（弧线）、耳朵、腮红（女）；眼睛在头高中线，间距≈一眼宽。
3. 发型剪影：发盖+刘海分束+鬓角+后发/马尾/发髻，长发用胶囊分束并做弹簧跟随；俯视角靠发型+配色辨人。
4. 躯干：上宽下窄梯形（圆柱缩放），胸/腹分层，领口、拉链/衣襟、腰带、衣摆；女版腰线收、裙摆锥体。
5. 四肢：肩球、上臂（袖）、前臂（肤）、手掌+手指（3-4 根小胶囊）、大腿、小腿、鞋（鞋面+鞋底+鞋头朝前）。
6. 配饰点睛：围巾、发带、耳环、拳套、漂浮法球、武器/光环，每系一个标志物。
## 预算与工程
- 每角色 mesh 40-60，几何段数低（球 12-16 段、胶囊 8-10 段），共享材质。
- 关节层级：髋→躯干→头/肩→上臂→前臂→手；髋→大腿→小腿→脚，动画只写 rotation。
- 敌人非人形也要有脸：发光眼、角、獠牙/下颌、爪、尾；Boss 加冠/披风/核心放大剪影。
## 验收
- 正面/侧面/俯视截图：能分男女、能分职业、脸不空白、手脚齐全。
