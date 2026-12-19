# AnalogLayoutSkills

[English](README.md) · 简体中文

8 个模拟 IC 版图设计技能。下表链接为中文手册，供用户阅读。Codex 默认安装英文版，中文手册不参与安装。

选层、尺寸和过孔生成以当前工艺规则为准。示例中的测量值不作为工艺限值。

| Skill | 用途 |
| --- | --- |
| [circuit-understanding](docs/zh-CN/circuit-understanding.md) | 读网表，核对器件尺寸、镜像比例和关键网络。 |
| [analog-floorplan](docs/zh-CN/analog-floorplan.md) | 规划器件位置、朝向、间距和[双极管阵列](docs/zh-CN/bjt-array.md)。 |
| [device-matching](docs/zh-CN/device-matching.md) | 检查差分对、[电流镜阵列](docs/zh-CN/current-mirror-array.md)和[电阻阵列](docs/zh-CN/resistor-array.md)的匹配。 |
| [guard-ring](docs/zh-CN/guard-ring.md) | 规划保护环，检查共井条件和衬底连接。 |
| [analog-routing](docs/zh-CN/analog-routing.md) | 规划[差分布线](docs/zh-CN/differential-pair-routing.md)、[多端汇线](docs/zh-CN/multi-terminal-routing.md)、屏蔽及[电源与回流](docs/zh-CN/analog-power-routing.md)。 |
| [via-design](docs/zh-CN/via-design.md) | 优先自动打孔，检查金属包围和[电容极板接出](docs/zh-CN/capacitor-access.md)。 |
| [layout-compaction](docs/zh-CN/layout-compaction.md) | 找出限制外框的器件和走线，比较面积与利用率。 |
| [layout-review](docs/zh-CN/layout-review.md) | 排查开短路、间距、匹配和[模块引脚](docs/zh-CN/module-pin-access.md)接线问题。 |

## 在 Codex 中安装

将下面这段话发到 Codex：

```text
$skill-installer 请从 https://github.com/XsXXsss/AnalogLayoutSkills 安装 README 列出的 8 个英文 Skill 目录，跳过 docs/ 和已安装的 Skill。
```

手动安装或更新时，复制仓库根目录下的完整技能目录，保留其中的 `references/` 子目录。

中文提问示例：`$device-matching 帮我检查这对差分管是否共心。`

[Codex Skills](https://learn.chatgpt.com/docs/build-skills) · [MIT License](LICENSE)
