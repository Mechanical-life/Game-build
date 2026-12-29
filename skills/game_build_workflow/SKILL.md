---
name: game-build-workflow
description: End-to-end workflow for AI agents building a game fast and reliably — scope cutting, core loop first, data-driven characters/skills, iteration rhythm, fundamentals before new systems. Use when starting a new game or planning a version.
---
# Game Build Workflow（游戏构建总流程）
自写规范，源于《灵域 Spirit》0.1.0–0.7.1 迭代实证。
## 第一版范围裁剪
- 先可玩核心：一个区域 + 移动/战斗/一个敌人类型 + 一个目标（委托/Boss）。地图扩大、势力、主线、联机全部后置。
- 用户说「全都要」时，把全部记入路线图，第一版只落地核心并明说；每版有得玩，不做半年空壳。
- 基本面（角色像人、操控方向、动画、帧率、反馈）不过关，不扩新系统。新功能掩盖不了旧问题。
## 数据驱动
- 角色=配置（属性/技能参数/配色/标志物/模型参数），新角色加配置不改核心代码；变形/偷技能/模拟技能都是配置复制与临时替换，架构预留。
- 技能统一结构：普攻/位移/技能1/技能2/大招，资源消耗（蓝条）、冷却、判定形状（扇形/直线/范围）字段化。
## 迭代节奏
- 每版一个主题（角色/动画/性能/内容），版本号递增，覆盖安装不丢存档（包名不变）。
- 交付前自查：截图看选人界面与游戏内角色、数值验算方向判定、帧时间而非 fps 计数。
- 汇报先说短板再说新增；未真机验证明说，不把测试包说成发布版。
## 引擎选型
- 第一版选交付最稳的（WebGL/Three.js 内嵌、Godot 等），说明理由；重引擎（Unreal/Unity）包体与构建链成本高，玩法验证后再评估迁移，数据驱动玩法可迁、渲染层重写。
- 免费管线优先：AI 生成立绘、CC0 模型、程序化建模；付费服务先给免费方案对比再让用户选。
