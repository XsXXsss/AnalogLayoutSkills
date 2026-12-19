# AnalogLayoutSkills

[English](README.md) · 简体中文

模拟 IC 版图设计只需安装一个 Skill：[`$analog-layout`](analog-layout/SKILL.md)。它按任务选读 8 个设计模块和 8 篇专题。安装内容为英文，下方的中文手册供用户阅读，不参与安装。

## 在 Codex 中安装

将下面这段话发到 Codex：

```text
$skill-installer 请从 https://github.com/XsXXsss/AnalogLayoutSkills 安装 analog-layout 目录。
```

手动安装时，复制整个 `analog-layout/` 目录，保留 `references/topics/`。从旧版升级时，先备份个人修改，再将原来 8 个独立的技能目录移出安装目录，统一使用 `$analog-layout`。

使用示例：`$analog-layout 检查这对差分管的质心和两侧边缘环境。`

## 中文手册

| 模块 | 用途 |
| --- | --- |
| [电路分析](docs/zh-CN/circuit-understanding.md) | 读网表，核对器件尺寸、镜像比例和关键网络。 |
| [布局规划](docs/zh-CN/analog-floorplan.md) | 规划器件位置、朝向、间距和[双极管阵列](docs/zh-CN/bjt-array.md)。 |
| [器件匹配](docs/zh-CN/device-matching.md) | 检查差分对、[电流镜阵列](docs/zh-CN/current-mirror-array.md)和[电阻阵列](docs/zh-CN/resistor-array.md)的匹配。 |
| [保护环](docs/zh-CN/guard-ring.md) | 规划保护环，检查共井条件和衬底连接。 |
| [布线](docs/zh-CN/analog-routing.md) | 规划[差分布线](docs/zh-CN/differential-pair-routing.md)、[多端汇线](docs/zh-CN/multi-terminal-routing.md)、屏蔽及[电源与回流](docs/zh-CN/analog-power-routing.md)。 |
| [过孔设计](docs/zh-CN/via-design.md) | 优先自动打孔，检查金属包围和[电容极板接出](docs/zh-CN/capacitor-access.md)。 |
| [面积优化](docs/zh-CN/layout-compaction.md) | 找出限制外框的器件和走线，比较面积与利用率。 |
| [版图审查](docs/zh-CN/layout-review.md) | 排查开短路、间距、匹配和[模块引脚](docs/zh-CN/module-pin-access.md)接线问题。 |

只检查质心时，阅读器件匹配篇即可。设计差分走线时，再查阅布线、差分布线和过孔设计。选层、尺寸和过孔生成以当前工艺规则为准，示例中的测量值不作为工艺限值。

[Codex Skills](https://learn.chatgpt.com/docs/build-skills) · [MIT License](LICENSE)
