# Image prompter skills

> Turn Claude Code into an image-prompt workspace for **Nano Banana** and **GPT-Image-2**: **select the model first, retrieve local patterns second, review directions before finalizing.**

**Quick links:** [Examples](#examples) · [Install & usage](#install--usage) · [What it actually does](#what-it-actually-does) · [Built-in commands](#built-in-commands) · [How it works](#how-it-works) · [Repository structure](#repository-structure) · [Acknowledgements](#acknowledgements)

**Other Languages:** [中文](README.zh-CN.md)

---

## What is this?

**Image prompter skills** is a local Claude Code skill workspace.
It is not just a generic “help me write a prompt” assistant. It is a **model-routed, retrieval-backed, option-first** workflow for image prompting.

This repository merges two previously separate prompt agents into a single root-level entrypoint, with explicit support for:

- **Nano Banana**
- **GPT-Image-2**

It is built for people who want:
- prompts tuned to different image models
- local-reference-backed prompt design instead of purely ad-hoc generation
- 2-3 directions before committing to one final prompt
- support for both text-to-image and image-to-image workflows

In one sentence:

> **This is not a skill that merely outputs one prompt. It is a local workflow that connects model selection, retrieval, option design, and final prompt finalization.**

---

## Examples

### Example 1: user did not specify a model yet

```text
User: Help me write a premium skincare poster prompt.

Agent: Which model do you want the prompt for: Nano Banana or GPT-Image-2?

User: GPT-Image-2

Agent: I’ll shape this for GPT-Image-2 first. Do you want a luxury commercial look, a minimal premium look, or a futuristic campaign look? Does the image need brand text?
```

The key behavior is not the prompt itself.
The key behavior is that it **does not guess the model and start writing blindly**.

### Example 2: image-to-image request

```text
User: Use this image as reference for Nano Banana, preserve the face and pose, and restyle it into a cinematic cyberpunk night scene.

Agent: I’ll structure this as a Nano Banana image-to-image edit. First I’ll preserve identity and pose, then I’ll transform environment, lighting, materials, and overall mood into a cinematic cyberpunk night scene. I’ll give you 2-3 directions before the final version.
```

The important part here is that it separates:
- what to preserve
- what to change
- how strong the edit should feel

### Example 3: option-first ideation

```text
User: Give me 3 directions first. Don’t jump to the final prompt.

Agent: Sure. I’ll retrieve local patterns for the selected model, then give you A / B / C directions — for example a commercial route, a narrative route, and a graphic-poster route — before finalizing anything.
```

This is useful when the user wants to compare directions rather than receive a single one-shot answer.

---

## Install & usage

This repository is a **runtime-only** workspace.
It does not rely on online retrieval, build scripts, or raw corpus processing during normal use.

### Requirements

Before using it, make sure:

- **Claude Code** is installed and working
- this repository root is opened as the **active workspace**
- the local runtime data files exist under `.claude/data/prompt-reference/`
- you are **not** running inside `legacy/nano-banana/` or `legacy/gpt-image-2/`

### Start checklist

Confirm the following:

1. You opened the repository root directory
2. The root contains:
   - `CLAUDE.md`
   - `.claude/skills/`
   - `.claude/data/prompt-reference/`
3. You are not working from the legacy folders
4. The main skill available is `/image-prompt-assistant`

### Main entrypoint

Start with:

```text
/image-prompt-assistant
```

Or simply ask in natural language, for example:

```text
Help me write a premium skincare poster prompt.
```

```text
Use this image as reference for Nano Banana, preserve the face and pose, and restyle it into a cinematic cyberpunk night scene.
```

If the model is not already specified, the first question should be:

```text
Which model do you want the prompt for: Nano Banana or GPT-Image-2?
```

### Step-by-step tutorial

#### 1. Open the root workspace
Open this repository root as your Claude Code workspace.
Do not open the legacy folders directly.

#### 2. Start the main skill
Invoke:

```text
/image-prompt-assistant
```

Or describe the image task directly.

#### 3. Choose the model
If the model is not already named, the agent will ask you to choose:
- **Nano Banana**
- **GPT-Image-2**

Example:

```text
User: Help me write a product poster prompt.
Agent: Which model do you want the prompt for: Nano Banana or GPT-Image-2?
User: GPT-Image-2
```

#### 4. Clarify only what is missing
Once the model is known, the agent may ask a few focused questions such as:
- what the subject is
- whether this is text-to-image or image-to-image
- what style or mood you want
- whether text must appear in the image
- what must be preserved if a reference image is involved

If your original request is already specific, this step should stay short.

#### 5. Review 2-3 directions
The agent retrieves local patterns and turns them into 2-3 clearly different directions.
You can then:
- choose **A**, **B**, or **C**
- ask for a hybrid such as **A+B**
- ask for another round

#### 6. Get the final prompt
Only after you confirm a direction will the agent generate the final prompt.
If useful, it can also provide:
- a concise version
- a reusable template version

### Common usage patterns

#### Text-to-image
```text
Help me write a GPT-Image-2 futuristic product-launch poster prompt.
```

#### Image-to-image
```text
Use this image as reference for Nano Banana, keep the identity and pose, and restyle it into a cinematic cyberpunk night scene.
```

#### Option-first
```text
Give me 3 directions first and do not jump to the final prompt.
```

#### Direct finalization
```text
Use GPT-Image-2. I already know the direction. Skip options and help me finalize the prompt.
```

---

## What it actually does

If you think of this repository as a workflow, it mainly does five things.

### 1. Model routing first
It does not treat all image models as interchangeable.
The first decision is always whether the task is for:
- `nano-banana`
- `gpt-image-2`

### 2. Local retrieval before invention
It tries to pull from local runtime data first:
- similar subjects
- similar styles
- similar use cases
- similar composition patterns
- reusable prompt structures

### 3. Direction design before finalization
Its default behavior is not “one answer now”.
Its default behavior is “review 2-3 directions first”.

### 4. Final prompt only after confirmation
The final prompt comes after the user chooses a direction.

### 5. Honest evidence strength
If local support is strong, it can lean on structured matches.
If direct support is weak, it falls back to category guidance.
If support is still thin, it says so instead of pretending there is exact corpus coverage.

---

## Built-in commands

These local skills can be invoked as slash commands inside Claude Code.

| Command | Purpose |
|---|---|
| `/image-prompt-assistant` | Main workflow entry. Selects the model, clarifies the task, retrieves local references, proposes directions, and finalizes the prompt. |
| `/prompt-corpus-retriever` | Retrieval-only skill for inspecting examples, reusable structures, and category guidance for the selected model. |
| `/prompt-option-designer` | Turns the request and retrieved evidence into 2-3 distinct prompt directions. |
| `/prompt-finalizer` | Converts an approved direction into a final prompt, optionally with concise or reusable-template variants. |

---

## Limits and boundaries

This section matters because the repository should **not pretend to be more certain than it really is**.

- The local databases are **offline runtime snapshots**, not exhaustive global knowledge
- It can reuse local structures and examples, but it cannot guarantee strong direct matches for every niche request
- Some image-to-image relevance is **heuristic**, not explicitly labeled in the source data
- It works against the **currently selected model only**; it does not automatically search across both models at once
- It can skip the option stage if you explicitly ask for direct finalization, but the default workflow still prefers option review first

In one sentence:

> **It is strong at structured, evidence-aware, model-specific image prompting — not at pretending every request has perfect corpus support.**

---

## How it works

The unified workflow now has four stages:

### 1. Model selection
It first checks whether the user already named a model.
If not, it asks: `Nano Banana` or `GPT-Image-2`.

### 2. Local retrieval
It enters the selected model’s runtime dataset and retrieves only from that model:
- `prompts.ndjson`
- `categories.json`
- `manifest.json` for diagnostics only

### 3. Direction design
It converts retrieval output into 2-3 meaningfully different directions instead of only one “answer-like” response.

### 4. Final prompt generation
After the user confirms A / B / C or a hybrid, it generates the final prompt.

---

## Repository structure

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

### Structure notes

- the root workspace is the only active runtime entrypoint
- `legacy/` keeps the old workspaces for migration comparison and reference
- legacy `.claude` folders were renamed to `_legacy_claude` to prevent duplicate slash-skill registration

---

## Why this repository exists

The motivation is straightforward.

There used to be two separate image-prompt agents, each tied to a different model.
In practice, users did not want to think about which directory to enter first. They wanted to know:

- which model am I targeting right now?
- what structure fits that model best?
- can I compare a few directions before finalizing?

So the current repository takes this approach:

> **Keep model-specific data independent, but unify the usage workflow into one entrypoint.**

That preserves model specificity while removing unnecessary workspace switching.

---

## Acknowledgements

This repository uses local runtime datasets derived from these upstream prompt sources:

- [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)
- [EvoLinkAI/awesome-gpt-image-2-prompts](https://github.com/EvoLinkAI/awesome-gpt-image-2-prompts)

Special thanks to the maintainers and contributors of those prompt collections.
Their public examples and structured prompt material made this unified local workspace possible.

---

## 中文摘要

这个仓库是一个统一的 Claude Code 图像提示词工作区，面向 **Nano Banana** 和 **GPT-Image-2**。
它先做模型分流，再做本地检索，默认先给多个方向供用户选择，最后才生成最终 prompt，并且会明确说明弱覆盖或启发式匹配的边界。