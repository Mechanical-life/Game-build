---
name: game-character-animation
description: Procedural character animation for browser/WebGL games — walk/run cycles, attack anticipation, casting, hit reactions, death, easing, follow-through, and performance budgets. Use when implementing or reviewing in-game character animation without skeletal assets.
---

# Game Character Animation (procedural)

自写规范（2026-12-29）。背景：为都市异能游戏找 GitHub 动画 skills 时，候选
`dylantarre/animation-principles`（MIT，300 个 SKILL.md）以 UI 动效为主、
非角色骨骼/程序动画，且克隆内容未通过执行风险检查，未复制安装；其余候选
多为视频/剧集动画生产流程，与游戏内角色动画无关。故以迪士尼十二原则的
公开知识 + 程序动画工程实践自写本规范，不含第三方代码或文本。

## 原则落地（游戏角色）

- **Anticipation（预备）**：攻击先反向蓄势 60–100ms 再出招；大招预备更长并配
  姿态+特效提示。预备不能拖慢手感：普攻总时长 ≤450ms，命中点在 40% 处。
- **Slow in/out（缓入缓出）**：所有关节旋转用缓动曲线，不用线性。
  出招 easeOutCubic，收招 easeInOut，落地 squash 用 easeOutBack。
- **Squash & stretch（挤压拉伸）**：落地/受击时身体 Y 压 0.92、XZ 胀 1.05，
  150ms 回弹；冲刺/闪现时沿运动方向拉伸 1.08。
- **Follow through（跟随）**：头发、围巾、披风、裙摆用弹簧滞后：
  `v += (target - x) * k * dt; v *= damping; x += v`，k≈60，damping≈0.82/帧@60fps
  （按 dt 归一）。手臂摆动相位比腿滞后 0.15π。
- **Arcs（弧线）**：挥臂走弧不走直线——肩旋转 + 肘弯曲组合；投射物走抛物线。
- **Secondary action（次级动作）**：呼吸（躯干微起伏 0.02、周期 ~2.4s）、
  眨眼/灵光脉动、待机重心左右微移。
- **Timing（时机）**：走路步频随速度线性映射（速度 0→满速，步频 0→2.2 步/s），
  振幅随速度从 0.35 增至 0.9 rad；跑步加身体前倾 8–12°。
- **Exaggeration（夸张）**：Boss 动作幅度 ×1.4、预备更明显（给玩家反应窗）；
  受击闪白/击退方向明确。
- **Staging / Appeal**：剪影可辨——发型、配饰、配色在俯视角也能区分角色与性别。

## 程序动画工程

- 关节层级：髋→躯干→头/肩→上臂→前臂；髋→大腿→小腿。没有前臂/小腿
  分件的挥臂像木棍，至少补前臂。
- 状态机：idle / walk / run / attack / cast / dodge / hit / death，
  状态切换做 80–120ms 姿态混合（lerp 当前姿态到目标姿态），不硬切。
- 姿态用目标值 + 阻尼趋近（critically damped spring 或 exp 衰减
  `x += (t-x)*(1-exp(-dt*λ))`，λ≈14 常规、22 出招），帧率无关。
- 死亡：倒地旋转 + 下沉/消散 600–900ms 后回收；不要瞬间消失。
- 受击：hitT 计时内身体后仰 + 闪白 emissive + 小击退，方向来自攻击者。

## 性能预算

- 动画更新只写 rotation/position/scale，不每帧分配 Vector3/Color/数组。
- 远距离（>45m）敌人降频更新动画（隔帧/四分之一），>70m 只更新位置。
- 特效粒子走对象池 + 上限，超限丢弃最旧；共享几何/材质。
- HUD/DOM 更新节流到 10Hz 以内；环境文本 4Hz；小地图 8Hz。
- 帧时间 EMA 显示在 HUD；自动画质以帧时间为准（>22ms 降档，<13ms 且
  持续 3s 升档），比 fps 计数更灵敏。
