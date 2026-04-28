# Image prompter skills

> 把 Claude Code 变成一个面向 **Nano Banana** 与 **GPT-Image-2** 的图像提示词工作台：**先选模型，再检索模式；先出方向，再做定稿。**

**快速导航：** [效果示例](#效果示例) · [安装与使用](#安装与使用) · [它到底做什么](#它到底做什么) · [内置指令](#内置指令) · [工作原理](#工作原理) · [仓库结构](#仓库结构) · [致谢](#致谢)

**Other Languages:** [English](README.md)

---

## 这是什么？

**Image prompter skills** 是一个本地 Claude Code skills 工作区。
它不是一个“随便帮你写 prompt”的通用助手，而是一个**按模型分流、基于本地检索、先给方向后定稿**的图像提示词工作流。

这个仓库把原先分开的两套提示词 agent 合并成了一个统一入口，并且明确支持：

- **Nano Banana**
- **GPT-Image-2**

它适合这类需求：
- 你希望提示词针对不同模型分别优化
- 你希望先看 2–3 个方向，而不是一上来就直接出最终 prompt
- 你希望 prompt 不是拍脑袋生成，而是尽量参考本地已有案例和结构
- 你同时需要文生图与图生图工作流

一句话说：

> **这不是一个直接替你“写一句 prompt”的技能，而是一套把“模型选择 → 检索 → 方案设计 → 最终定稿”串起来的本地工作流。**

---

## 效果示例

### 示例 1：用户没有先说模型

```text
用户：帮我写一个高端护肤海报提示词。

Agent：你想先为哪个模型写提示词：Nano Banana 还是 GPT-Image-2？

用户：GPT-Image-2

Agent：我先按 GPT-Image-2 来做。你更想要偏商业大片、极简高级，还是偏未来科技感？画面里需要品牌文案吗？
```

这里最重要的不是 prompt 本身，而是它**不会在模型还没确定时就直接乱写**。

### 示例 2：图生图需求

```text
用户：基于这张图给 Nano Banana 写图生图提示词，保留人物脸和姿势，改成电影感赛博朋克夜景。

Agent：我会按 Nano Banana 的图生图方向来组织：先保留身份和姿势，再改环境、灯光、材质和整体气质。我会先给你 2–3 个方向，再做最终版。
```

这里的重点是它会先明确：
- 保留什么
- 改什么
- 改动强度大概多强

### 示例 3：先出方向，不直接定稿

```text
用户：先给我 3 个方向，不要直接出最终 prompt。

Agent：可以。我会先基于所选模型检索本地模式，然后给你 A / B / C 三个方向：比如偏商业、偏叙事、偏平面海报，再由你选一个做最终定稿。
```

这类工作流适合需要“先比较，再决定”的场景，而不是只求一句一次性输出。

---

## 安装与使用

这个仓库是一个**纯运行时**工作区。
不依赖在线检索，不需要构建脚本，也不要求你在运行时重新处理原始语料。

### 运行要求

开始前请确认：

- 你已经安装并能正常使用 **Claude Code**
- 你打开的是本仓库的**根目录**
- 根目录下存在：
  - `CLAUDE.md`
  - `.claude/skills/`
  - `.claude/data/prompt-reference/`
- 你当前**不是**在 `legacy/nano-banana/` 或 `legacy/gpt-image-2/` 目录下运行

### 使用步骤

#### 1. 打开仓库根目录
把这个仓库根目录作为当前 Claude Code 工作区打开。

#### 2. 调用主技能
在 Claude Code 里输入：

```text
/image-prompt-assistant
```

或者直接自然语言提需求。

#### 3. 先确定模型
如果你的需求里没有明确说明模型，第一步会先问：

```text
你想先为哪个模型写提示词：Nano Banana 还是 GPT-Image-2？
```

如果你已经在第一句话里写清楚模型，Agent 会直接跳过这一步。

#### 4. 补充最少必要信息
模型明确后，Agent 只会问少量关键问题，例如：
- 主体是什么
- 是文生图还是图生图
- 风格、气氛、构图希望是什么
- 是否需要文字
- 如果有参考图，哪些信息必须保留

#### 5. 查看 2–3 个方向
Agent 会先检索本地参考，再给你 2–3 个明确不同的方向。
你可以：
- 选择 **A** / **B** / **C**
- 要求混合，例如 **A+B**
- 要求再来一轮

#### 6. 生成最终 prompt
在你确认方向后，Agent 才会输出最终 prompt。
必要时还可以附带：
- 精简版
- 模板版

### 常见使用方式

#### 文生图
```text
帮我写一个 GPT-Image-2 的未来科技产品发布海报 prompt。
```

#### 图生图
```text
基于这张图给 Nano Banana 写图生图提示词，保留人物身份和姿势，改成电影感赛博朋克夜景。
```

#### 先看方向
```text
先给我 3 个方向，不要直接出最终 prompt。
```

#### 直接定稿
```text
使用 GPT-Image-2。我已经确定方向了，跳过选项，直接帮我整理成最终 prompt。
```

---

## 它到底做什么？

如果把这个仓库看成一套工作流，它主要做 5 件事：

### 1. 先做模型分流
它不会默认把所有图像模型当成同一个东西来写。
第一步先判断你要的是：
- `nano-banana`
- `gpt-image-2`

### 2. 先检索本地模式，不直接拍脑袋输出
它会优先从本地运行时数据库里找：
- 相似主题
- 相似风格
- 相似用途
- 相似构图
- 可复用模板结构

### 3. 先出方案，不急着定稿
它默认不是“直接给一句话”，而是先给 2–3 个方向，让你先比较。

### 4. 最后才做最终 prompt
只有你确认了方向，它才进入最终 prompt 生成。

### 5. 明确告诉你证据强弱
如果本地匹配很强，它会偏向 structured match。
如果直接匹配不足，它会回退到 category guidance。
如果覆盖仍然很弱，它会直接说明，而不是假装有充分依据。

---

## 内置指令

这些本地 skills 可以在 Claude Code 中作为 slash commands 使用。

| 指令 | 用途 |
|---|---|
| `/image-prompt-assistant` | 主工作流入口。负责选模型、澄清需求、检索参考、给出方向并最终定稿。 |
| `/prompt-corpus-retriever` | 只做检索。适合先查看所选模型的本地案例、结构和 category guidance。 |
| `/prompt-option-designer` | 把需求和检索结果整理成 2–3 个方向。 |
| `/prompt-finalizer` | 把确认后的方向整理成最终 prompt，并可附带精简版或模板版。 |

---

## 边界与限制

这部分很重要，因为它决定了这个仓库**不会假装自己无所不能**。

- 本地数据库是**离线运行时快照**，不是全量世界知识
- 它会尽量参考已有结构，但不保证所有风格、题材、任务都有强匹配
- 图生图相关性有时是**heuristic 推断**，不是一定存在显式标注
- 它会针对**当前选定模型**工作，不会默认同时跨两个模型做混合检索
- 如果你要求跳过选项阶段，它可以直接定稿，但默认仍然推荐先看方向

一句话概括：

> **它擅长做“有结构、有依据、有分流”的图像提示词工作流，不擅长假装所有需求都有完美数据库支撑。**

---

## 工作原理

这个仓库现在的统一流程，可以概括成 4 个阶段：

### 1. 模型选择
优先识别用户是否已明确说明模型。
如果没有，就先问 `Nano Banana` 还是 `GPT-Image-2`。

### 2. 本地检索
进入对应模型的数据目录，只针对该模型做检索：
- `prompts.ndjson`
- `categories.json`
- `manifest.json`（仅诊断）

### 3. 方向设计
把检索结果转成 2–3 个明显不同的方向，而不是只有一个“看起来像答案”的输出。

### 4. 最终定稿
在用户确认 A / B / C 或混合方案后，再生成最终 prompt。

---

## 仓库结构

```text
.
├─ CLAUDE.md
├─ README.md
├─ README.zh-CN.md
├─ .claude/
│  ├─ skills/
│  │  ├─ image-prompt-assistant/
│  │  ├─ prompt-corpus-retriever/
│  │  ├─ prompt-option-designer/
│  │  └─ prompt-finalizer/
│  └─ data/
│     └─ prompt-reference/
│        ├─ nano-banana/
│        │  ├─ prompts.ndjson
│        │  ├─ categories.json
│        │  └─ manifest.json
│        └─ gpt-image-2/
│           ├─ prompts.ndjson
│           ├─ categories.json
│           └─ manifest.json
└─ legacy/
   ├─ nano-banana/
   └─ gpt-image-2/
```

### 结构说明

- 根目录是唯一的正式运行入口
- `legacy/` 保留旧工作区，用于迁移参考和结果对照
- 旧工作区里的 `.claude` 已改名为 `_legacy_claude`，避免重复注册 slash skill

---

## 为什么会有这个仓库？

这个仓库的出发点很简单：

原来有两套独立的图像提示词 agent，分别服务不同模型。
但实际使用时，用户并不关心要进入哪个目录，他们更关心的是：

- 我现在要写哪个模型的 prompt？
- 这个模型应该用什么风格和结构？
- 能不能先给我几个方向，再定稿？

于是现在的做法变成了：

> **保留不同模型的数据独立性，但把使用入口合并成一个统一工作流。**

这样既保留模型针对性，也减少了工作区切换成本。

---

## 致谢

本仓库使用的本地运行时数据，来自以下上游数据源仓库的整理、抽取或派生：

- [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)
- [EvoLinkAI/awesome-gpt-image-2-prompts](https://github.com/EvoLinkAI/awesome-gpt-image-2-prompts)

感谢这些提示词数据仓库的维护者与贡献者。
正是他们整理和公开的案例集合，使这个统一的本地 prompt 工作区成为可能。

---

## English summary

This repository is a unified Claude Code prompt workspace for **Nano Banana** and **GPT-Image-2**.
It routes by model first, retrieves local prompt patterns second, proposes multiple directions before finalization, and stays explicit about weak or heuristic coverage.
