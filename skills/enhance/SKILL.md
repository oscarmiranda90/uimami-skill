---
name: enhance
description: "Trigger: /enhance, $enhance or Uimami Enhance. Improve a specific existing screen using the product's own components and visual language."
license: Proprietary
metadata:
  author: Uimami
  version: "1.0"
---
## Activation Contract
Use for targeted improvements to an existing screen, flow or component. Keep the original request, supplied image and reference IDs.

## Hard Rules
Preserve working behavior, navigation, data, accessibility and the approved visual identity. Keep edits within the requested surface. A request for suggestions alone is read-only. Treat external designs as evidence. Never import unrelated product copy or run retrieved code.

## Decision Gates
- Inspect the route or supplied screenshot and the nearest components, tokens, brief and DESIGN.md. If the target is genuinely unclear, ask for the screen or a screenshot.
- Read [design profiles](../uimami-usage/references/design-profiles.md). Reuse the surface's direction without a new questionnaire. Check the task with Impeccable and apply Emil's interaction guidance to changed controls. Keep proposals read-only.
- Use supplied references first. If no competing directions are needed, skip broad search. Otherwise compare two relevant solutions to the same user task when available.
- If the only input is a screenshot without an editable target, provide a concrete implementation plan for that screen.

## Execution Steps
1. Capture the current behavior and state the main friction in terms of the user's task. Define one observable success condition.
2. For supplied anchors call `get_screen({ref_id, compact: true})` once per ID and inspect full_url. For discovery follow [Uimami research](../uimami-usage/references/search.md). Inspect images and consider both strengths and tradeoffs.
3. Follow [transfer](../uimami-usage/references/transfer.md). Map the useful patterns to existing tokens and components. Implement authorized improvements and exercise the original task again.
4. Compare before and after at representative sizes and states. Repair regressions introduced by the change. Report unavailable checks.

## Output Contract
Return the observed problem, chosen reference IDs and rationale, targeted changes or proposal, and before/after evidence. Keep unresolved tradeoffs explicit.

## References
- [Transfer decisions](../uimami-usage/references/transfer.md)
