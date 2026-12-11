# Making a static ad

The steps below need a static render tool (`generate_static_ad`), which Yolodex's own chat has once the Yolodex team turns static ads on for the workspace. Without one, the image can't be made in this conversation. In another assistant connected to Yolodex, say that finished statics are made in Yolodex's own chat; in Yolodex's chat, say static ads aren't on for this workspace yet and the Yolodex team turns them on. Either way, offer a written static brief instead.

Start from the image the person asked to have made. Use their brief when they have one. A request to see examples of an ad format calls for existing ads. A request for a written static brief ends with the brief.

When the person names a saved brief, read it with `get_brief` before composing the image. Use its link or ID if supplied. For a title, search `list_briefs` with the title or a distinctive phrase. Carry the brief’s placement, copy, visual treatment and assets into the render. If the named brief is missing, ask for its link. A request for a new ad with no named brief can proceed directly.

## Choose the render

On a Studio page, read the selected render, aspect and batch size from the current page snapshot. Use the exact run the person cited or selected.

- **New ad.** Use `generate_static_ad` with a direction, copy slots and an explicit product choice. With no prior render in scope, or when the person asks to start fresh, leave out `basedOnRunId`.
- **Edit a Studio render.** Set `basedOnRunId` and pass the changed creative fields. Unspecified copy, scene, colours, product and aspect carry over. If the source used compliance documents, pass those IDs again in `complianceNotes.documentIds`. Find them in the earlier render call or read the source with `get_static_ad_run`. Describe the logo, badge or product angle the user wants by name. The renderer selects assets from the catalogue. An edit of a Studio image needs no search of the Meta account.
- **Remix.** For fresh compositions from the same render's original brief, use `remix_static_ad` with its run ID. For the same image at another placement, use `reframe_static_ad`.
- **Remake an ad from the Meta account.** Find the original as described below and use it as the source of a new render.

## Prepare a new ad or an edit

For a new direction, start the compliance and research reads together. On a regulated edit, include complianceNotes.documentIds alongside the changed creative fields. The renderer reads constraints from the documents passed with this call.

- **Compliance.** Before writing a health or efficacy claim, find the workspace’s governing documents with `search_documents` (type `compliance`). Search returns excerpts. Call `fetch_documents` with the returned IDs and `fullContent: true`, or use the full text already read in this chat. Draft the claim within those rules. This includes dental and oral-care claims, menopause, mental health, sleep, anxiety, weight, energy, focus, mood, hormones and supplements. Financial and age-restricted offers use the same procedure. Generic lifestyle, apparel, accessories and food or drink without health claims can skip this read. Pass every document ID you used in `complianceNotes.documentIds`. The renderer reads their current text. If the user challenges a restriction, quote the passage, name the document and ask them to confirm before proceeding. Keep the same IDs on the render.
- **Voice and angle for a new direction.** Read relevant customer reviews through run_sql (`reviews(query)`, including verbatim customer language), the brand's own creative through search_ads_manager, and tracked competitors' ads through `competitor_ads(query)`. Use Reddit or survey evidence where relevant. Use the sources for an angle and the customer's language. Substantiate claims with the brand's own material.

Use the person's copy, art direction and selected assets. For a product ad, use a product photo from get_brand_context (`brand-asset:<id>`) or the image of an own ad (`own-ad:<id>`). Pass `productRef: null` for a deliberately product-free design. The renderer has the brand's fonts. Choose copy slots for the format, such as a quote and attribution, and pass palette roles and colours chosen for this ad. The renderer does not preload the brand book.

For a remake, respect the scope the person named (product, audience, persona, campaign or angle). Discover the workspace's keys and values with list_parsed_name_fields and list_parsed_name_values. Use the matching `parsedFilters` on search_ads_manager, without a semantic query, sorted by the person's metric. Take about three candidates. Inspect them in order with get_own_ad_details until the hook, visible text, speech and scenes match. A bundle or free gift rules out a candidate for a single-product request. If none qualifies, say why. Recreate the chosen ad's archetype, angle, wording and scene within the requested scope. Leave out `basedOnRunId`, which takes a Studio render.

## Start the render

Use one call with `count` for several takes of the same direction, including an edit. In Studio, use the selected batch size for those takes. When the person asks for distinct concepts or gives several directions, send their separate calls together, each with its own direction and copy. Keep the total to the number requested.

In chat, acknowledge the start in one short sentence and wait for the completion message. Describe the concept, copy or research only if the person asks. Without a chat, call get_static_ad_run for each run with `waitSeconds: 45` until each has finished, then deliver them in the same reply. Follow [references/static-ad-result.md](static-ad-result.md) for the finished runs.
