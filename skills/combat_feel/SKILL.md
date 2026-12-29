---
name: combat-feel
description: Action combat feel — facing-based sector hit detection, telegraphs, hit-stop, damage numbers, screen shake, and the four feedback classes (player hits, player hurt, enemy attacks, enemy hurt). Use when combat feels empty or unfair.
---
# Combat Feel（战斗手感）
自写规范，源于《灵域》普攻判定与反馈迭代。
## 判定
- 普攻面对面才打到：距离上限 + 朝向夹角（扇形约 120°，半角 62°）双条件；背对/侧面打空并给提示，不自动转身锁敌（锁敌要做成显式功能）。
- 技能判定形状字段化：扇形/前方目标/连锁/范围；大招可保留范围判定。
- 数值验算：正前方命中、45° 命中、侧面/背对打空，写进自查。
## 四类反馈（缺一不可）
1. 玩家攻击命中：伤害飘字、顿帧（hit-stop 40–70ms）、击退、敌人闪白、命中音效、弧光特效。
2. 玩家被攻击：屏幕红闪、震屏、击退、受击动作、血条变化、受击音效、无敌帧闪烁。
3. 敌人攻击：前摇蓄势动作 + 地面红圈提示 + 蓄势音，延迟命中给闪避窗；闪避成功给提示。
4. 敌人被攻击：闪白、硬直（打断移动与攻击）、击退、后仰、死亡倒地消散。
## 节奏
- 普攻总时长 ≤450ms，命中点在 40% 处；预备 60–100ms 不拖手感。
- 自适应难度：越打越强、死亡降难度，参数平滑不跳变。
