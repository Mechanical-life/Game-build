# Game-build

让 AI 快速、稳定、高质量构建游戏的技能库。

不是游戏成品仓库，是一套给 AI agent 用的游戏构建技能（skills）：把真实项目里踩过的坑——角色不像人、摇杆反向、动画僵硬、卡顿、攻防没反馈、立绘被裁成半身——变成可复用的规范、检查清单和模板，让下一个游戏第一版就避开。

English version: [README.en.md](README.en.md)

## 定位

- **快**：数据驱动角色/技能、模板骨架、第一版范围裁剪法，先可玩再扩系统。
- **稳**：基本面交付检查（角色、操控、动画、帧率、反馈）不过关不扩新系统；数值验算+截图自查，不靠感觉交付。
- **高质量**：战斗手感、动画原则、性能预算、多设备适配都有量化标准。

## 结构

```
skills/      技能本体（每个目录一份 SKILL.md，agent 可直接加载）
templates/   项目骨架与配置模板
cases/       真实项目案例（踩坑与修复记录）
docs/        路线图与贡献说明
```

## 技能清单（v1）

| 技能 | 用途 |
|---|---|
| game_build_workflow | 游戏构建总流程：需求拆解→核心循环→第一版范围→迭代 |
| mobile_action_game_delivery_check | 基本面交付检查：角色像人/操控方向/动画/帧率/攻防反馈 |
| game_character_animation | 程序化角色动画：走跑/攻击三段/施法/受击/死亡 |
| procedural_character_modeling | 程序化人形建模：头身比/五官/发型/服装分层 |
| game_portrait_art_direction | 选人立绘：生成/切分/压缩/离线打包 |
| threejs_game_performance | Three.js 性能：draw call/对象池/自适应画质 |
| combat_feel | 战斗手感：扇形判定/前摇/顿帧/飘字/震屏/四类反馈 |
| multi_device_adaptation | 多设备适配：安全区/折叠屏/触屏布局/画质档位 |
| packaging_delivery | 打包交付：APK 构建/签名/版本/诚实报告 |

## 使用方式

把 `skills/` 下需要的技能目录复制到你的 agent 技能目录，或在构建游戏前让 agent 先读对应 SKILL.md。技能是纯文档规范，不含可执行脚本，不依赖付费服务。

## 贡献

新技能请按现有格式：一份 SKILL.md，写清触发场景、量化标准、检查清单、反面案例。来自真实项目的坑最受欢迎——注明项目与版本。详见 [docs/ROADMAP.md](docs/ROADMAP.md)。

## 许可

见 [LICENSE](LICENSE)。
