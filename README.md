# AnalogLayoutSkills

[English](#english) · [简体中文](#简体中文) · [MIT License](LICENSE)

Eight Markdown skills for analog IC layout, from reading a netlist to reviewing a routed design.

八个面向模拟集成电路版图的设计 Skill，覆盖从网表解读到布线后审查的全过程。

## English

Start with one design question. **Does this ABBA pair really share a centroid? Will moving a block left reduce the layout area?** Pick the skill that addresses it, supply the relevant design data, and ask for a calculation or a comparison.

Each folder contains one `SKILL.md` written in Chinese. You can request answers in English. The skills are independent of any particular PDK, layout editor, or intermediate representation. They contain design instructions, not Cadence SKILL programs or an EDA connection.

### Choose a skill

| Skill | When to use it | What to ask for |
| --- | --- | --- |
| [circuit-understanding](circuit-understanding/SKILL.md) | Starting from a schematic or CDL/SPICE netlist | Map devices to functional groups, reconcile `W`, `nf` and `m`, and flag sensitive nets and ambiguous constraints. |
| [analog-floorplan](analog-floorplan/SKILL.md) | Choosing device folds, row order and orientation | Compare placements using actual device boundaries, pin access, well spacing and routing corridors. |
| [device-matching](device-matching/SKILL.md) | Checking a differential pair, mirror or passive array | Compute weighted centroids and compare orientation, edge dummies and potential parasitic imbalance in paired routes. |
| [guard-ring](guard-ring/SKILL.md) | Separating well and substrate domains | Map bulk biases and taps, then trace ring continuity on each layer and the return path to the supply. |
| [analog-routing](analog-routing/SKILL.md) | Connecting terminals, groups and top-level pins | Compare routes by layer, length, bends and via count, including shields and power returns. |
| [via-design](via-design/SKILL.md) | Sizing a contact, via array or multilayer stack | Check PDK-evaluated arrays against the available window, enclosure and conductor width on both sides. |
| [layout-compaction](layout-compaction/SKILL.md) | Investigating whitespace or a wide array | Identify which edges set the footprint and compare area, utilization and matching risks before and after a move. |
| [layout-review](layout-review/SKILL.md) | Reviewing a candidate independently | Trace physical opens and shorts against the intended nets; separate measured findings from unverified claims. |

### Try it without an EDA tool

Open [device-matching/SKILL.md](device-matching/SKILL.md), attach or paste the full file into your AI assistant, then send this prompt:

```text
Use the device-matching instructions. Answer in English.
A differential pair has four identical, equally weighted units in one row.
From left to right: A B B A. Their x centers are 0, 2, 5 and 8 µm.
Do the branches share a centroid? Show the math. What remains unverified?
```

**Expected check:** A is centered at `(0 + 8) / 2 = 4 µm`; B at `(2 + 5) / 2 = 3.5 µm`. The offset is **0.5 µm** despite the ABBA order. Coordinates alone cannot predict electrical offset.

### Use with Codex

1. Clone this repository: `git clone https://github.com/XsXXsss/AnalogLayoutSkills.git`
2. Copy the skill folders you want into `.agents/skills/` at the root of **your design project**. For example, the resulting file should be `my-ota/.agents/skills/device-matching/SKILL.md`.
3. In Codex CLI or the IDE extension, type `$` in the chat to select a skill. In the example above, replace `device-matching` with `$device-matching`. See [OpenAI’s skill guide](https://learn.chatgpt.com/docs/build-skills).

For a new operational transconductance amplifier (OTA), install the first two skills, attach your netlist and try:

```text
Use $circuit-understanding and $analog-floorplan for the attached OTA netlist.
List the matched devices, sensitive nets and any ambiguous W/nf/m conventions.
Compare two row arrangements for input symmetry and output access.
If device geometry is missing, list what you need before assigning coordinates.
```

### What to provide

- **Planning:** a schematic or netlist, top cell, pin roles, bias domains and matching or current requirements.
- **Physical checks:** target process design kit (PDK) rules, evaluated device and via shapes, and layout geometry with units and layer names. A net label alone does not prove continuity.
- **Signoff:** supply actual DRC, LVS, extraction or EM/IR reports for the checks you want reviewed. The skills do not run or replace these tools.

### Case study: why moving one block saved no area

In the [bandgap compaction example](layout-compaction/SKILL.md), the bottom row still set the right edge after the upper blocks moved left. A second candidate also changed eight edge dummies from four fingers each to two. The footprint fell from **120.86 × 95.79 µm** to **110.70 × 95.79 µm** (8.41% less area). The dummy change was experimental: its effect on matching and temperature drift still needed verification.

## 简体中文

**排成 ABBA 就一定共心吗？右侧模块左移，整块版图就能缩小吗？** 从手头的问题出发，选一个对应的 Skill，提供设计数据，让模型算出结果或比较不同方案。八个 Skill 可以单独用，也可以组合用。

每个目录只有一份中文 `SKILL.md`，不依赖特定工艺、版图编辑器或中间表示。这里的 Skill 是给模型阅读的设计指南，不是 Cadence SKILL 程序，也不内置 EDA 连接工具。

### 如何选用

| Skill | 适用场景 | 可以让模型做什么 |
| --- | --- | --- |
| [circuit-understanding](circuit-understanding/SKILL.md) | 电路理解：拿到原理图或 CDL/SPICE 网表 | 划分功能组，核对 `W`、`nf`、`m` 与实际器件数量，找出敏感网络和待确认的约束。 |
| [analog-floorplan](analog-floorplan/SKILL.md) | 布局规划：选择折叠方式、行序和朝向 | 结合实际器件边界、端口接出、井间距和走线通道，比较不同排布。 |
| [device-matching](device-matching/SKILL.md) | 器件匹配：检查差分对、电流镜或无源阵列 | 计算加权质心，对比器件朝向、边界 dummy 环境和配对走线的寄生失配风险。 |
| [guard-ring](guard-ring/SKILL.md) | 保护环：划分井域与衬底域 | 明确体端偏置、井接触和衬底接触的位置，逐层检查环是否闭合、回流路径是否完整。 |
| [analog-routing](analog-routing/SKILL.md) | 模拟布线：从器件接出到组间互连和顶层引脚 | 按层比较线长、拐点和过孔数，检查关键网屏蔽及供电回流。 |
| [via-design](via-design/SKILL.md) | 接触孔与过孔：单孔、阵列或多层堆叠 | 根据目标 PDK 的实际求值结果，检查窗口能放多少孔、上下层包围和承接线宽是否足够。 |
| [layout-compaction](layout-compaction/SKILL.md) | 面积优化：压缩留白、调整阵列宽度 | 找出决定整体尺寸的边界，对比移动前后的面积、利用率和匹配风险。 |
| [layout-review](layout-review/SKILL.md) | 版图审查：独立复核候选方案 | 对照预期网络追踪物理开路和短路，区分实测结论与尚未验证的项目。 |

### 不连接 EDA，先试一个例子

打开 [device-matching/SKILL.md](device-matching/SKILL.md)，把完整文件作为附件或文本发给模型，再输入：

```text
按 device-matching 的方法检查这个差分对。
四个相同、等权的单元位于同一行，从左到右为 A B B A，
中心横坐标依次为 0、2、5、8 µm。
两支是否共心？请列出计算过程，并说明哪些结论目前无法验证。
```

**对照结果：** A 支质心横坐标为 `(0 + 8) / 2 = 4 µm`，B 支为 `(2 + 5) / 2 = 3.5 µm`。虽然排列是 ABBA，两支质心仍相差 **0.5 µm**。仅凭这些坐标无法推断电气失调。

### 在 Codex 中使用

1. 克隆仓库：`git clone https://github.com/XsXXsss/AnalogLayoutSkills.git`
2. 将需要的 Skill 文件夹完整复制到**你的设计项目**根目录下的 `.agents/skills/`。例如，复制后应能找到 `my-ota/.agents/skills/device-matching/SKILL.md`。
3. 在 Codex CLI 或 IDE 扩展的对话框中输入 `$` 选择 Skill。上例中的 `device-matching` 可写成 `$device-matching`。详见 [OpenAI 官方使用指南](https://learn.chatgpt.com/docs/build-skills)。

例如，准备为跨导放大器（OTA）做布局时，安装表中的前两个 Skill，附上网表，然后输入：

```text
请用 $circuit-understanding 和 $analog-floorplan 分析附件中的 OTA 网表。
列出匹配器件、敏感网络，以及 W、nf、m 定义不明确的地方。
给出两种行排列方案，比较输入对称性和输出端接出难度。
若缺少器件几何，请列出确定坐标前还需要哪些数据。
```

### 需要提供哪些数据

- **方案规划**：原理图或网表、顶层单元、引脚功能、偏置域，以及匹配或电流要求。
- **物理检查**：目标工艺设计套件（PDK）的规则、实际求值后的器件和过孔图形，以及标明单位和层名的版图几何。网络同名不能证明物理连通。
- **签核复核**：按需提供真实的 DRC、LVS、寄生提取或 EM/IR 报告。这些 Skill 不执行也不替代签核工具。

### 案例：为什么只移动上方模块，面积没有变？

在[带隙基准版图压缩案例](layout-compaction/SKILL.md)中，上方模块左移后，底排仍决定整块版图的右边界。另一个候选方案还将八颗边界 dummy 从每颗四指改为两指，外框从 **120.86 × 95.79 µm** 缩至 **110.70 × 95.79 µm**，面积减少 **8.41%**。缩减 dummy 属于实验方案，对匹配和温漂的影响仍需验证。

## License / 许可证

[MIT](LICENSE) © 2026 XsXXsss
