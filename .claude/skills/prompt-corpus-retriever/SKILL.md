---
name: prompt-corpus-retriever
description: Retrieve relevant examples and prompt-writing patterns from the selected model's structured local prompt reference DB first, then from category profiles.
when_to_use: Use when the prompt generator needs local examples, reusable structures, or evidence-backed patterns before proposing options.
user-invocable: true
---

# Prompt Corpus Retriever

Use the local prompt reference database for the selected model as the default offline retrieval library.

## Required context
Before retrieving, the model must be known.
Supported normalized values:
- `nano-banana`
- `gpt-image-2`

If the model is not known yet, ask the user to choose Nano Banana or GPT-Image-2 before continuing.

## Primary sources by model
### `nano-banana`
Search these first, in order:
- `.claude/data/prompt-reference/nano-banana/prompts.ndjson`
- `.claude/data/prompt-reference/nano-banana/categories.json`

Use this as diagnostic support when needed:
- `.claude/data/prompt-reference/nano-banana/manifest.json`

### `gpt-image-2`
Search these first, in order:
- `.claude/data/prompt-reference/gpt-image-2/prompts.ndjson`
- `.claude/data/prompt-reference/gpt-image-2/categories.json`

Use this as diagnostic support when needed:
- `.claude/data/prompt-reference/gpt-image-2/manifest.json`

## Retrieval stages
### Stage 1: Structured DB retrieval
Search the selected model's `prompts.ndjson` first.
Find examples that match by one or more of:
- use case
- subject
- style
- composition
- layout
- lighting treatment
- typography or text-in-image requirements
- parameterized template structure
- likely image-to-image editing language
- mode and reference needs

Treat the structured DB as sufficient when:
- at least 3 retrieval-ready candidates exist
- and they cover at least 2 of the user’s key dimensions such as use case, subject, style, composition, modality, or text-in-image needs

### Stage 2: Category-profile fallback
If direct case-level structured coverage is weak, consult the selected model's `categories.json`.
Use category profiles to recover:
- likely style tendencies
- likely subject tendencies
- common composition patterns
- text-in-image expectations
- category-specific prompt guidance
- representative case ids to inspect next if needed
- evidence strength for how much confidence to place in the category

Trigger category fallback when:
- fewer than 3 strong structured matches exist
- top matches are mostly partial or metadata-only
- the request is broad or abstract enough that category guidance is more useful than direct case similarity

### Stage 3: Coverage limit handling
If structured matches and category guidance are both weak:
- say local runtime coverage is limited
- do not imply exact corpus support
- prefer honest guidance over fabricated specificity

## Ranking heuristics
Prefer examples that are:
1. closest in use case
2. closest in visual style
3. closest in subject matter
4. structurally reusable
5. especially explicit and controllable
6. retrieval-ready with usable prompt text
7. higher-confidence and less metadata-only

## Template detection
Treat prompts as reusable-template candidates if they include:
- obvious placeholder slots
- modular prompt sections
- compositional formulas that can be repurposed
- compact repeatable directives for poster, UI, portrait, or screenshot generation
- `{argument ...}` style patterns when visible

## Image-to-image heuristics
The local corpora may not explicitly label modality.
Infer possible image-to-image relevance from wording such as:
- reference image
- provided image
- preserve face
- same composition
- keep pose
- based on the image
- restyle this image
- edit this image
- identity preservation

If image-to-image relevance is inferred rather than explicit, label it as a heuristic.
For `nano-banana`, treat heuristic image-to-image matching as especially important to disclose.

## Output format
Return 3-5 candidates in a compact structure.
For each candidate include:
- title
- selected model
- source layer:
  - `structured-db match`
  - `category-profile fallback`
- source file or anchor when available
- why it matches
- useful prompt pattern to borrow
- whether it looks parameterized
- whether it looks text-to-image, image-to-image, or uncertain

If coverage is weak, say so explicitly and state which layer you had to use.