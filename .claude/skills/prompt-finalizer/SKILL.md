---
name: prompt-finalizer
description: Convert an approved prompt direction into a polished final text-to-image or image-to-image prompt for the selected model.
when_to_use: Use only after the user has confirmed a direction or explicitly requested a direct final prompt.
user-invocable: true
---

# Prompt Finalizer

Turn an approved direction into a strong final prompt.

## Required context
Keep the selected model explicit:
- `nano-banana`
- `gpt-image-2`

If the model is not known yet, do not finalize. Ask the user to choose Nano Banana or GPT-Image-2 first.

## Preconditions
Only run after:
- the user picked an option
- or the user explicitly asked to skip the option stage

If the direction is still ambiguous, ask for the missing detail before finalizing.

## Text-to-image finalization
Produce a prompt that is concrete and visually controllable.
Whenever useful, cover:
- primary subject
- scene or setting
- style
- lighting
- mood
- composition or camera framing
- materials, texture, or rendering cues
- layout or text instructions
- constraints or avoidances if they materially improve the output

## Image-to-image finalization
Structure the prompt with explicit sections or clauses for:
- preserve
- transform
- style execution
- edit strength
- fidelity priorities
- output composition or aspect ratio

Be very clear about what should remain intact versus what should change.

## Optional output variants
If useful, include one or more of:
- concise version
- detailed version
- reusable template version

## Reusable template behavior
When the task is repetitive or parameterizable, prefer a template style with obvious placeholders.
You may use patterns inspired by reusable structures found in the selected model's database, but the final output should stay readable for the user.

## Honesty rules
- Keep the selected model explicit in the result.
- If the approved direction relied mainly on category-profile guidance rather than a close case-level match, do not present it as if it came from an exact corpus example.
- If local runtime coverage was weak, keep the final wording honest rather than pretending it is corpus-backed.
- For `nano-banana`, preserve the caveat when image-to-image support was inferred heuristically.

## Final output shape
Use this order when possible:
1. Selected model
2. Final prompt
3. Concise version
4. Reusable template version
5. Brief usage note

Keep the result polished and ready to paste into the selected image model.