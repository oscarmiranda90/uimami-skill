# Find usable references

- Start with one `search_screens` call. Use a short public task phrase, hybrid mode, the relevant kind (usually screen), `diverse_families: true` and `limit: 6`. Add a reliable domain or an essential filter. Example for the recipe project:
  ```json
  {"query":"receta","domain":"food","kind":"screen","mode":"hybrid","diverse_families":true,"limit":6}
  ```
- Use `list_taxonomy` only for unknown labels. Prefer platform, screen type and appearance in ranking candidates unless mandatory. Reserve `has_html: true` for explicit editable-source requirements. Inspect the previews and discard irrelevant results. Different families alone do not establish visual variety.
- If fewer than two usable directions remain, retry once with fewer optional filters and a shorter task phrase. For lexical fallback try a singular keyword in the catalog language, such as receta for a student recipe app. Keep required constraints, retain strong first-pass matches and deduplicate by ID. Explain cross-platform analogies. If none qualify, state the gap and ask which constraint can change or request an image.
- Compare structure, navigation, density and hierarchy against the actual user task. Prefer a different solution over a similar-looking screen in another color. For a flow, use a confirmed family value with `list_family_screens` only when needed. Read another page via next_offset only for missing evidence.
- Reuse similar results already returned by full `get_screen`. Request `similar_screens` only for additional alternatives. On timeout or rate limits, keep useful results and explain what's missing. Use `get_credits` only for plan questions. A null quota does not imply unlimited use.
