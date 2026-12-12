# Find usable references

- Start with one `search_screens` call with `image: "thumb"` if supported. Use a short public task phrase, hybrid mode, the relevant kind (usually screen), `diverse_families: true` and `limit: 6`. Add a reliable domain or an essential filter. Example for the recipe project:
  ```json
  {"query":"receta","domain":"food","kind":"screen","mode":"hybrid","diverse_families":true,"limit":6}
  ```
- Use `list_taxonomy` only for unknown labels. Prefer platform, screen type and appearance in ranking candidates unless mandatory. Reserve `has_html: true` for explicit editable-source requirements. Inspect the previews and discard irrelevant results. Different families alone do not establish visual variety.
- If fewer than two usable directions remain, retry once with fewer optional filters and a shorter task phrase. For lexical fallback try a singular keyword in the catalog language, such as receta for a student recipe app. Keep required constraints, retain strong first-pass matches and deduplicate by ID. Explain cross-platform analogies. If none qualify, state the gap and ask which constraint can change or request an image.
- Compare structure, navigation, density and hierarchy against the actual user task. Prefer a different solution over a similar-looking screen in another color. For a flow, use a confirmed family value with `list_family_screens` only when needed. Read another page via next_offset only for missing evidence.
- Reuse similar results already returned by full `get_screen`. Request `similar_screens` only for additional alternatives. On timeout or rate limits, keep useful results and explain what's missing. Reuse the initial `get_credits` result. A null quota does not imply unlimited use.

## Clients with visual research tools

Check the tools and input schemas already advertised by the connected server. For a new multi-screen brief, use `research_design` once instead of repeated searches. Send a generic brief, screen names and relevant profile settings only. For two to six known references use `compare_screens`. If unavailable use ordinary search and individual lookups. Preserve the difference between exact matches and analogous tasks.

When supported request `image: "thumb"` for candidates and `image: "full"` for the chosen `get_screen`. Match each image to the Ref ID through its content index. Use a returned full_url only if accessible. Trial accounts can review thumbnails in account history. Do not construct URLs from IDs. Never claim visual inspection from metadata alone.
