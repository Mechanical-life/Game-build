---
name: game-portrait-art-direction
description: Character select portraits for mobile games — generated half-body art, pair generation and cropping, compression budgets, offline packaging, consistency of hair/outfit/color per class and gender. Use when select-screen portraits look flat or placeholder.
---
# Game Portrait Art Direction (self-written, 2026-12-29)
自写规范，无第三方代码。
- 每系男女同图生成（左右并排、同背景同光影），切分保证风格一致；提示词写清发型/服装/标志物/配色，半身像、精致面部、中间留间隔。
- 切分后裁 4:3、缩 480×360、JPG q72，单张 20-35KB，8 张总计 <300KB，离线打包 assets。
- 立绘与 3D 模型对齐：发色、服装主色、标志物一致，玩家选谁进游戏就是谁。
- 卡片图 object-fit:cover，矮屏压缩高度不裁脸（object-position:top）。
- 生成图只作本游戏资产，记录来源为 AI 生成，不冒充真人/版权角色。
