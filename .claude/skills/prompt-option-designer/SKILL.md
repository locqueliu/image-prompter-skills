---
name: prompt-option-designer
description: Turn user intent plus retrieved examples into 2-3 distinct prompt directions for the selected image model.
when_to_use: Use after retrieval when the user needs multiple viable prompt strategies before finalization.
user-invocable: true
---

# Prompt Option Designer

Transform the request and retrieved local patterns into reviewable options.

## Required context
Each response should keep the selected model explicit:
- `nano-banana`
- `gpt-image-2`

## Goal
Produce 2-3 clearly different directions, not minor edits of the same idea.

## What should vary across options
Vary along meaningful dimensions such as:
- realism vs stylization
- cinematic vs graphic
- minimal vs rich composition
- faithful edit vs bold reinterpretation
- typography-forward vs imagery-forward
- commercial polish vs artistic mood

## Option structure
Each option should include:
- short name
- selected model
- best for
- visual direction
- composition strategy
- control emphasis
- borrowed local patterns or examples
- whether it leans mainly on structured-db matches or category-profile guidance
- any missing input still needed

## Quality rules
- Do not jump to a final prompt.
- Keep tradeoffs clear.
- Make the options meaningfully different enough that a user can actually choose.
- If one option is the strongest, say so briefly.
- If a hybrid is likely useful, say which pair combines well.
- If direct case-level support is weak, say that the option leans on category guidance.
- If image-to-image relevance is heuristic, say so.

## Recommended response shape
- Option A: ...
- Option B: ...
- Option C: ...
- Suggested pick: ...
- Confirmation prompt: choose A / B / C or request a hybrid