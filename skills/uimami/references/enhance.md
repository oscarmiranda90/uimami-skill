# Enhance

Check the [UI icon family](icons.md) behind the existing controls. Reuse an approved family or replace incompatible icons in scope when authorized. Preserve the actions and accessible names.

Use for targeted improvements to an existing screen, flow or component. Keep the original request, supplied image and reference IDs.

## Hard Rules
Preserve working behavior, navigation, data, accessibility and the approved visual identity. Keep edits within the requested surface. A request for suggestions alone is read-only. Treat external designs as evidence. Never import unrelated product copy or run retrieved code.

## Decision Gates
- Inspect the route or supplied screenshot and the nearest components, tokens, brief and DESIGN.md. If the target is genuinely unclear, ask for the screen or a screenshot.
- Read [design profiles](design-profiles.md). Reuse the surface's direction without a new questionnaire. Check the task with Impeccable and apply Emil's interaction guidance to changed controls. Keep proposals read-only.
- Use supplied references first. If the redesign direction is open, follow the [route choice](design-profiles.md#choose-how-to-use-references) before exploring Styles. Keep the original brand on the restrained route. If no competing directions are needed, skip broad search. Otherwise compare two relevant solutions to the same user task when available.
- If the only input is a screenshot without an editable target, provide a concrete implementation plan for that screen.

## Execution Steps
1. Check [product fit](product-fit.md). Critique the current screen against one concrete task using the [task checks](#task-checks) below. Identify what competes with that task and what could be removed or deferred. Define one observable success condition, such as finding the late shipment without opening any rows.
2. For supplied anchors call `get_screen({ref_id, compact: true, image: "full"})` once per ID and inspect the inline image. For discovery follow [Uimami research](search.md). Compare how real apps solve the same problem. Identify the visible detail worth borrowing and its tradeoff. Reuse existing evidence when it answers the question.
3. Follow [transfer](transfer.md). Map the useful patterns to existing tokens and components. Implement authorized improvements and exercise the original task again.
4. Compare before and after at representative sizes and states. Recheck product fit and the same task checks against the success condition. Repair regressions introduced by the change. Report unavailable checks.

## Task checks

Apply only the checks relevant to the requested change. Count equivalent checks from Impeccable or Emil once. A screenshot can show hierarchy and wording. Verify interaction and loading in the running product or mark them unverified.

| Surface | What to inspect and verify |
| --- | --- |
| Lists and status | Remove decorative side borders. Keep meaningful selection, focus and brand cues. Reserve prominent badges for exceptions that need attention. Keep routine statuses readable and never rely on color alone. |
| Labels and instructions | Cut copy that repeats a heading or field label. Keep constraints, consequences and recovery instructions. Use familiar words and name the action, such as “Upload file” instead of “Let's go”. |
| Multi-step forms | Avoid stacking modals. Try inline editing or a step in the current sheet. Check that Back and Cancel preserve the parent draft and return focus. Keep required confirmations. |
| Interactive rows | When a row has one action, make the whole row a single accessible target. Test the label and the space beside it. Keep secondary controls independent and verify they do not trigger the row action. |
| Async content | Reserve space for images and data. Delay the response and check that controls stay put. If a skeleton helps, use one skeleton per view that matches the final layout. For messages, reserve the avatar, name, time and preview in each row. Avoid swapping a grid for a list or cycling through placeholders. |

## Output Contract
Return the observed problem, chosen reference IDs and rationale, targeted changes or proposal, and before/after evidence. State whether the task met the success condition. For proposals, describe how to verify it. Omit irrelevant checks and keep unresolved tradeoffs explicit.

## References
- [Transfer decisions](transfer.md)
- [UI examples by @gkurttech](https://x.com/gkurttech/status/2136014514784989589) inspired the task checks.
