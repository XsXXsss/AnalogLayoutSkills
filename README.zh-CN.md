# AnalogLayoutSkills

[English](README.md) · 简体中文

一个模拟 IC 版图设计 Skill：[`$analog-layout`](analog-layout/SKILL.md)。按电路类型和具体问题选读。安装包为英文，中文手册供阅读。

## 在 Codex 中安装

将下面这段话发到 Codex：

```text
$skill-installer 请从 https://github.com/XsXXsss/AnalogLayoutSkills 安装 analog-layout 目录。
```

手动安装时，复制整个 `analog-layout/` 目录，保留所有子目录。从旧版升级时，先备份个人修改，再将原来 8 个独立的技能目录移出安装目录，统一使用 `$analog-layout`。

直接用自然语言描述需求，例如：`$analog-layout 只检查这版带隙的共 C 极和过孔端头，保留原版。`

需要书面记录时，可选用[版图需求模板](docs/zh-CN/layout-request.md)。

## 按电路查阅

先满足电气、匹配、隔离、工艺和项目硬下限。**先选整块面积小的，面积相同时再比有效利用率，最后比较关键走线和布线复杂度。** 案例注明实测、规划对照或淘汰原因。网表推导不代表已画过或验证过版图。

| 电路与设计要点 | 案例或依据 |
| --- | --- |
| [带隙基准](docs/zh-CN/circuits/bandgap.md) | [共 C 极、过孔端头未收齐](docs/zh-CN/cases/bandgap.md) |
| [差分对](docs/zh-CN/circuits/differential-pair.md) | [双指 MOS 共漏、槽宽、栅接触间距、衬底横条断口](docs/zh-CN/cases/differential-pair.md) |
| [电流镜与偏置](docs/zh-CN/circuits/current-mirror.md) | [大比例输出的分行与汇线](docs/zh-CN/cases/current-mirror.md) |
| [跨导放大器（OTA）](docs/zh-CN/circuits/ota.md) | [体端遗漏、边界器件对利用率的影响](docs/zh-CN/cases/ota.md) |
| [两级运放与补偿网络](docs/zh-CN/circuits/opamp.md) | [漏极误并风险、叠孔漏计](docs/zh-CN/cases/opamp.md) |
| [施密特触发器](docs/zh-CN/circuits/schmitt-trigger.md) | [网表匹配但间距违规](docs/zh-CN/cases/schmitt-trigger.md) |
| [动态比较器](docs/zh-CN/circuits/comparator.md) | 网表推导：复位、再生和输出极性 |
| [低压差稳压器（LDO）](docs/zh-CN/circuits/ldo.md) | 网表推导：反馈采样点与功率管接口 |
| [ADC 与 DAC 子电路](docs/zh-CN/circuits/data-converters.md) | 网表推导：采样反馈与电流选通 |
| [锁相环电荷泵](docs/zh-CN/circuits/charge-pump.md) | 网表推导：充放电开关与分流负载 |

## 中文手册

| 模块 | 用途 |
| --- | --- |
| [电路分析](docs/zh-CN/circuit-understanding.md) | 读网表，核对器件尺寸、镜像比例和关键网络。 |
| [布局规划](docs/zh-CN/analog-floorplan.md) | 规划器件位置、朝向、间距、[MOS 共漏](docs/zh-CN/mos-drain-sharing.md)和[双极管阵列](docs/zh-CN/bjt-array.md)。 |
| [器件匹配](docs/zh-CN/device-matching.md) | 检查差分对、[电流镜阵列](docs/zh-CN/current-mirror-array.md)和[电阻阵列](docs/zh-CN/resistor-array.md)的匹配。 |
| [保护环](docs/zh-CN/guard-ring.md) | 规划保护环，检查共井条件和衬底连接。 |
| [布线](docs/zh-CN/analog-routing.md) | 规划[差分布线](docs/zh-CN/differential-pair-routing.md)、[多端汇线](docs/zh-CN/multi-terminal-routing.md)、屏蔽及[电源与回流](docs/zh-CN/analog-power-routing.md)。 |
| [过孔设计](docs/zh-CN/via-design.md) | 说明[层次化自动落孔](docs/zh-CN/hierarchical-vias.md)、包孔等宽和[电容极板接出](docs/zh-CN/capacitor-access.md)。 |
| [面积优化](docs/zh-CN/layout-compaction.md) | 找出限制外框的器件和走线，比较面积与利用率。 |
| [版图审查](docs/zh-CN/layout-review.md) | 排查开短路、间距、匹配和[模块引脚](docs/zh-CN/module-pin-access.md)接线问题。 |

只检查质心时，阅读器件匹配篇即可。设计差分走线时，再查阅布线、差分布线和过孔设计。选层、尺寸和过孔生成以当前工艺规则为准，示例中的测量值不作为工艺限值。

[Codex Skills](https://learn.chatgpt.com/docs/build-skills) · [MIT License](LICENSE)
