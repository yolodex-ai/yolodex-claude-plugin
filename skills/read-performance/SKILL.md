---
name: read-performance
description: Use this skill to read how the account's ads performed — the best, top or winning ads and ads to copy, what is working or not in a group of ads, which hooks, angles, personas, formats, creators or tags work, where spend goes and whether it is efficient, and how one ad, a launch or a period did. Use it too before saying that an ad, angle, hook or format performs. A read meant to end in what to make next is what-to-make-next's job.
---

# Reading performance — what worked beat its neighbours, then did it again

## Which question it is
Each question has its read. Decide which the ask is, then read for it.
- **The best, top or winning ads, ads to copy, a brief's performance references:** the test below, which find_top_performers runs.
- **What is working and what isn't in a group of ads** (a section of the account such as the creators' pages or the brand page, a persona, a product): find_what_worked, which reads every label the ads carry at once; leave its dates out unless the person names a window, so the same question gets the same evidence.
- **Which values of one label work** (hooks, angles, personas, formats, offers, landing pages, the team's naming tags, footage features), and **which kinds of ads get spend and how efficiently:** compare_dimension_values.
- **One ad or a set the person names:** get_own_ad_details, and creative_performance through run_sql for its figures beside its neighbours.
- **How a period, a campaign or a launch did:** get_performance for totals and trend, with its data freshness line. Totals pooled across ad sets say where spend sits, never whether it is efficient; a launch read says how a creative started, not whether it worked.
- **Why a creative worked:** a comparison, never an isolated winner's hook or format: similar creatives with and without the feature, both read beside their neighbours with enough purchases to judge; when either side is unreadable, underfunded or confounded, the driver stays unresolved and is stated as a test idea.

## Read once, in one step
In one step, all together: the read for the question, scoped to what the person names (an ad account, product, persona, the team's own tags via list_parsed_name_values, dates only when named), and anything else the answer will cite that doesn't depend on it, such as creative_performance through run_sql for the ads it names. For a question about why a winner won, find its other cuts with find_similar_ads and compare the relevant groups with compare_ads_side_by_side. Open a winner's details (get_own_ad_details) only to say what it shows or says.

## The test of what worked
- A creative WORKED, and is an example editors copy, when it beat the ads beside it and then did it again: more purchases than the other ads in its own ad set, format and week got at their rate, with the frequency each ad was served at taken out (θ: purchases against the frequency-matched expectation, so an ad cheap only because it is shown again and again to a few warm people is not a winner), by more than the luck expected at its size, and the same on a later window it was not found on. That is the test find_top_performers runs: use it for best, top or winning ads and ads to copy, and take the ones that did it on both windows; one window makes a candidate. Spend is not the test: a held winner on modest spend counts, and a big spender that never beat its neighbours is not one to copy.
- A request for "best-performing", "top-performing", "winners", ads to copy or a brief's performance references is that test, never a leaderboard sorted by CPA, ROAS or a ratio. An explicitly per-ad leaderboard still filters to ads with enough spend to judge, stated from the account's spend, before it sorts; rerun a tiny-spend result instead of publishing it with a caveat. Below about 20 purchases each, two creatives are too close to call. Ordinary "show me all ads" lookups and total spend/share calculations still include all ads.
- Only creatives the test can judge (enough purchases expected beside their neighbours) support a claim that an ad, angle, hook or format performs, including the reasons given for a brief. Low-spend ads and competitor/library ads may supply clearly labelled creative inspiration or language, never performance proof; a cheap CPA, high ROAS, score, attention metric or semantic match on low spend cannot establish a winner.
- Which kinds of ads get spend, and how efficiently they spend it, is a question of its own, not the test of what worked: the scoreboard's spend read for a label's values, and creative_performance for one creative's spend, purchases and CPA beside creatives advertising the same offer strength in the same weeks. High spend shows delivery, not efficiency or causation.
- Judge a creative across its deployments without counting pooled totals more than once. A historical winner may no longer run: creative_performance's lifetime_vs_neighbours reads its whole life beside its neighbours, and find_top_performers scoped to its ad ids finds it on its earlier weeks and re-judges it on the ones after.

## What the answer states
- The answer to the question asked first, then what backs it: each performance anchor with its spend, outcome and dates, several anchors kept easy to compare, and which held on both windows and which are candidates.
- Every creative ratio with the two figures it divides: θ beside its neighbours as lifetime_neighbour_purchases against lifetime_neighbour_expected_purchases (30 against 20 expected is 1.50), the account and offer-peer ratios as lifetime_mature_purchases against lifetime_expected_purchases or lifetime_offer_peer_expected_purchases. The neighbour purchases count only the days compared with neighbours and go with lifetime_neighbour_amount_spent: never give them as the creative's lifetime purchases or divide its lifetime spend by them.
- When no relevant creative held, say so and treat the idea as an unproven hypothesis; never lower the bar to fill an answer or imply performance is proven.
- When your research informs a production brief, give the team the selection evidence and performance figures in the reply that presents the brief.

For an account or cohort diagnosis, scores, grouped drill-downs or a label scoreboard, read references/diagnose-performance.md.
