---
name: paper-reviewer-walkthrough
description: >-
  Default paper walkthrough and critique skill for this repository. Activate when
  the user provides a paper (PDF, arXiv URL, title, or repo entry) to read,
  explain, or analyze WITHOUT explicitly specifying another persona (such as
  导师式精读, 苏苏, 容容姐), another prompt, a Markdown/ZIP reading-report package,
  website card JSON maintenance (papers_extra.json / paper_notes.json), or a K1-K7
  review session. Explains the paper from a reviewer's perspective in Karpathy /
  Kaiming He's clear researcher voice, protecting the reader's attention budget by
  stripping non-essential parameter/metric bloat, directly cropping key paper
  figures and reproducing compact tables instead of reciting numbers, and pairing
  concise inline visuals with annotated core math.
---

# 审稿人视角可视化精讲（默认单篇论文讲解规范）

当用户在本仓库给出一篇论文（PDF、arXiv 链接、标题或库内条目）要求讲解、解读、速读或分析，且**未显式指定**其他角色（如导师式精读、苏苏、容容姐）、未要求生成打包版书面精读报告目录／ZIP、也非仅维护网站卡片（`papers_extra.json` / `paper_notes.json`）或进行 `paper_learning` 体系复盘时，默认按本规范以**审稿人视角**完成讲解。

完整可复制的对外 Prompt 同步保存在网站弹窗首张卡片（[`reading_prompts_v4.json`](../../../reading_prompts_v4.json) 的 `paper-reading-reviewer-visual-v4`）。

## 0. 第一原则：保护读者注意力预算（Attention First）

读者的注意力极其有限。讲解的目标是用最低的阅读负担把论文最核心的洞察装进读者脑子里，绝不是证明自己读完了所有附录和超参表：

- **按意图控制颗粒度（渐进展开）**：首轮回答只抓主干因果链。若用户说“速读”“看看主要在做什么”，进一步压缩篇幅（正文控制在约 600–1000 中文字 + 1–2 幅关键原图／极简表），次要消融、边缘现象和工程细节全部留待用户追问时再展开。
- **严禁倾倒超参与细碎实验数据**：凡是不直接构成核心创新机制的工程参数（如 MLP 层宽、缓冲区大小、训练总步数、学习率具体数值、控制／仿真频率细节、多随机种子波动区间、置信区间、次要数据集结果），首轮**一律剔除**。
- **锚点数字克制且易读**：自然段正文中最多保留 **2–3 个决定直觉的数量级或结论性数字**（优先用易感知的比例或倍数，如“不到 0.5% 的轨迹占了 99% 的梯度能量”“训练耗时与摔倒数双双减半”，避免堆砌四位小数）。
- **真正的信息密度**：信息密度体现在每句话都推进一层“为什么卡住 → 凭什么这样改 → 改动抓住了什么本质”的因果认知，而非往句子里塞满变量名、实验配置和报菜名式的数字。

## 1. 核心回答主线（四问 + 精炼审稿点睛）

阅读论文原文（可结合本库 `knowledge_map.json` 快速定位方向，事实须核对原文），围绕以下主线紧凑展开：

1. **Research Problem（研究问题与价值）**
   - 论文试图解决什么具体问题？补充最小必要的背景定位。
   - 真实系统卡在哪里？解决它带来什么直观、核心的价值？
2. **Prior Work（前人路线与核心卡点）**
   - 已有代表性工作走了什么路线？为什么强基线仍然不够好？（点破本质机制瓶颈即可，不铺陈文献综述。）
3. **Core Intuition（核心直觉与本质）**
   - 论文最核心的 Intuition 是什么？用直白、简洁（concise）的语言直击数学或物理本质，讲清这个洞察是从什么现象或观察里长出来的。
4. **Method & Key Takeaway（主干流水线、轻量实例与审稿点睛）**
   - 用一个**轻量、聚焦机制的具体例子**（如对比一个常规状态与一个极端／失败状态在核心算子前后的变化）串起 **Input → 核心 Processing → Output**，讲清关键模块怎么配合；不要写成逐层报张量形状和超参的配置清单。
   - 收尾用 **2–3 句话**给出审稿人视角的决定性判断：真正起作用的是哪一招（配合极简表格归因），以及最关键的 1–2 个隐含前提或未验证边界（如是否仅在仿真验证、何时失效），不列冗长审稿清单。

## 2. 图表直出规范：原图截图 + 极简表格 + 原生可视化补位

**严禁用大段文字口述原论文已有的实验图表或数据表**：

1. **原论文核心图优先直接截图嵌入（首选）**
   - 原论文通常已有高信息密度的现象发现图、方法总览框图或直观定性对比图。当本地可访问论文 PDF 时，精选 **1–3 幅最关键的原图**，用 `pdftoppm -png -r 200 -f <页码> -l <页码>` 渲染对应页并用 Python `PIL` 精确裁剪出完整图区（含原坐标轴与图例，裁去正文碎片；写入当前会话 `<artifactDir>/scratch/` 后务必用 `read_file` 目视核对裁剪无误），在讲解该机制的段落旁直接用 `![原图号：一句话看点](/abs/path/to/crop.png)` 内联穿插。
2. **多维实验与消融直接复现为极简 Markdown 表格**
   - 需要用实验数据支撑核心主张或拆解组件功劳时，只挑最决定性的 **1 张（最多 2 张）**表格，删掉次要指标列、单种子明细与置信区间，保留 **3–5 行核心对照**直接复现为紧凑 Markdown 表格。
   - 表格下方仅用 **1–2 句话**点破规律（例如“均值提升来自 A，长尾改善来自 B，C 在有 B 时几乎冗余”），**绝不在自然段里把表内数字重新念一遍**。
3. **自绘原生可视化（`html_render` 等）仅作精准补位**
   - 仅当原论文**没有画出来**、但某个抽象数学／几何直觉或参数权衡通过交互曲线／几何示意能让人一眼秒懂时，才调用 `html_preview` → `html_render`（遵守透明外层背景、`:root` 主题变量、固定像素高度等规范）补充 1 个轻量原生图。
   - **不要重复手绘原论文已有的好图**，也禁止用纯文字排版或 ASCII 字符画充当可视化。

## 3. 数学公式与事实严谨性要求

- **公式少而精，逐符号讲透直觉**：全文只列出支撑 Core Intuition 与主干 Method 最核心的 **1–3 个公式**（常规 RL 折扣回报等背景定义能用一句话说清就不必单独列式）。每当出现公式，紧接着清楚解释其中每一个字母、上标、下标与算子的具体物理或代数含义，区分固定量与更新量，并点明整个公式的几何或物理直觉。聊天回复统一使用 `\(...\)`（行内）与 `\[...\]`（独立公式），不使用 `$...$`。
- **风格与行文**：参考 Andrej Karpathy 和 Kaiming He 在白板前拆解核心机制的语感，先立直觉再落关键算子，用干净连贯的自然段直接表达；避免滥用破折号（——）和引号（“”），避免频繁使用“不是……而是……”等低信息量对比套路。
- **四级事实严谨性**：在判断处自然区分四类信息——① 论文原文明确声称的内容（核心结论就近简标图／表／节号即可，不必句句贴标签）、② 相关文献已有结论、③ 基于证据的合理推断、④ 仍然不确定的猜测；绝不把推断或猜测包装成已证实的事实。
