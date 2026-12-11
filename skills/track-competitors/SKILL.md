---
name: track-competitors
description: Use when someone asks which brands compete for their customers, wants to find or verify a rival’s Facebook page, or asks Yolodex to start tracking a competitor’s ads.
---

# Find and track competitors

Start with what the team sells, who buys it and the market they want to learn about. Use the workspace’s own brand and existing tracked brands. If those aren’t in view, get_brand_overview lists them. For a named rival, go straight to identifying the right page. For suggestions, inspect the brand’s website, its own ads and public evidence of what potential rivals sell and advertise. Choose businesses a buyer could realistically choose for the same need in that market. Give the team the names and a short distinction where it helps them choose. A request for a shortlist ends with a shortlist.

Track the brands the team names for tracking or selects from the suggestions. Resolve each with find_facebook_page_id. Pass the bare brand name and the market as country. If the team supplied a website, include it. A Facebook page URL or handle that the team gave you or that you actually found can be looked up directly. The lookup already tries alternative page names and a website link when useful. Wait for its finished result before choosing a page.

Read brandPageIds alongside the candidates’ pageId, pageName and market. An exact spelling shared by several pages is insufficient. When several returned brand pages could represent different markets or businesses, ask which the team means. If none is identified, briefly say what the lookup tried and ask for the official website or Facebook page. A skipped or unresolved rival can be picked up later.

For each confirmed competitor, call add_brand with its exact returned pageName as name and pageId as facebookPageId. An already tracked brand needs no second setup. Confirm which names actually saved. Tracking starts background collection of its ads and reviews. To answer what a rival is advertising, inspect its collected ads. Their presence, longevity or creative content alone cannot establish its spend or sales.

If the team asks to replace a tracked competitor’s Facebook page, verify the intended page first. Get the ID of the incorrectly tracked competitor from get_brand_overview. An owner or admin must untrack the wrong competitor with remove_brand first, because a workspace can already track a competitor under the same name. A member can ask their workspace admin to do this. Untracking keeps that page’s public ads and reviews in the shared directory. Then any workspace member can add the verified page with add_brand. If the page is right and its shared name or logo is wrong, the Yolodex team can correct that detail.
