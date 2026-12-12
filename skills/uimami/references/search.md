# Find usable references

## Icons and other visual assets

For icon inspiration start with `search_icons({query, image: "thumb", limit: 6})`. For other visual material use `search_assets` with a category, family or style; use `list_asset_categories` only to resolve unknown labels. Keep the query generic and short. These tools read the curated asset library, independently of interface search, and consume the same allowance. Asset IDs start with `ua_`; inspect a selected item with `get_asset({ref_id, image: "full"})`. Never send an asset ID to `get_screen`, invent component code or infer a reuse license from its presence. Inspect the pixels and borrow only the requested visual ideas within the product's icon conventions.

## Interface references

- Start with one `search_screens` call with `image: "thumb"` if supported. Use a short public task phrase, hybrid mode, the relevant kind (usually screen), `diverse_families: true` and `limit: 6`. Add a reliable domain or an essential filter. Example for the recipe project:
  ```json
  {"query":"receta","domain":"food","kind":"screen","mode":"hybrid","diverse_families":true,"limit":6}
  ```
- Use `list_taxonomy` only for unknown labels. Prefer platform, screen type and appearance in ranking candidates unless mandatory. Reserve `has_html: true` for explicit editable-source requirements. Inspect the previews and discard irrelevant results. Different families alone do not establish visual variety.
- If fewer than two usable directions remain, retry once with fewer optional filters and a shorter task phrase. For lexical fallback try a singular keyword in the catalog language, such as receta for a student recipe app. Keep required constraints, retain strong first-pass matches and deduplicate by ID. Explain cross-platform analogies. If none qualify, state the gap and ask which constraint can change or request an image.
- Check [product fit](product-fit.md) before shortlisting. Use category and task terms first. Include a dominant theme in discovery only when the brief or approved identity supports it. A featured analogy can guide a specific control while its aesthetic stays out of scope.
- Compare structure, navigation, density and hierarchy against the actual user task. Prefer a different solution over a similar-looking screen in another color. For a flow, use a confirmed family value with `list_family_screens` only when needed. Read another page via next_offset only for missing evidence.
- Reuse similar results already returned by full `get_screen`. Request `similar_screens` only for additional alternatives. On timeout or rate limits, keep useful results and explain what's missing. Reuse the initial `get_credits` result. A null quota does not imply unlimited use.

## Clients with visual research tools

Check the tools and input schemas already advertised by the connected server. For a new multi-screen brief, use `research_design` once instead of repeated searches. Send a generic brief, screen names and relevant profile settings only. For two to six known references use `compare_screens`. If unavailable use ordinary search and individual lookups. Preserve the difference between exact matches and analogous tasks.

When supported request `image: "thumb"` for candidates and `image: "full"` for the chosen `get_screen`. Match each image to the Ref ID through its content index. Use a returned full_url only if accessible. Trial accounts can review thumbnails in account history. Do not construct URLs from IDs. Never claim visual inspection from metadata alone.

### Check the role and the rendered size

Select navigation icons and sales images independently. Inspect the subject at the intended display size. A pictogram tagged as an illustration is still a pictogram. When selling food, use a representative photo of each dish or drink in the menu and on its detail screen. Check the preparation, filling and serving size against the item. A small sales thumbnail has the same job as the larger photo. Keep illustrations for supporting brand elements.

When the tool schema supports it, pass `placement` to `search_assets`, `search_icons` or `get_asset`. For example, a 360 × 280 pt dish on a 3× screen uses `{"role":"product_photo","width_px":1080,"height_px":840,"fit":"cover"}`. Use `menu_icon` for navigation and `product_image` for general product imagery. Check `visual_role` and `warnings` on each candidate. Treat `icon_as_product_image` and `product_photo_required` as mismatches. For `verify_product_photo`, inspect the pixels because the art category mixes photography and other media. Report `raster_upscale` with the source size and required rendered size, then choose a larger source or reduce the rendered size.

If the catalog lacks a match, check authorized product photography within the project scope. Report a missing photo and keep the design in review if no suitable source is available. A storefront, generic stock image or placeholder cannot satisfy this check. Apply the visual check even on clients without the new placement role.

If placement is unavailable, compare the width and height ratios manually. Use the smaller ratio for contain and the larger for cover or stretch. Warn when the ratio exceeds one. Compare against the actual packaged file too. A vector original can still have a low-resolution PNG export.
