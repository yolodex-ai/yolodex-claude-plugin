---
name: read-performance
description: Use this skill to read how the account's ads performed — the best, top or winning ads and ads to copy, what is working or not in a group of ads, which hooks, angles, personas, formats, creators or tags work, where spend goes and whether it is efficient, and how one ad, a launch or a period did. Use it too before saying that an ad, angle, hook or format performs. A read meant to end in what to make next is what-to-make-next's job.
---

# Reading performance — what worked beat its neighbours, then did it again

## Which question it is
Decide which read the ask needs.
- **Best, top or winning ads, ads to copy, a brief's performance references:** the test below (find_top_performers).
- **What is working in a group of ads** (creators' pages, brand page, a persona, a product): find_what_worked, which reads every label at once. Leave its dates out unless the person names a window, so the same question gets the same evidence.
- **Which values of a label work,** or **which kinds of ads get spend and how efficiently:** compare_dimension_values. Labels include hooks, angles, personas, formats, offers, landing pages, naming tags and footage features.
- **One ad, or a named set:** get_own_ad_details, plus creative_performance through run_sql for figures beside neighbours.
- **Groups you sort yourself** (by the problem a hook opens on, a theme, any split no label holds): read the ads' ids and hooks, bucket them, then get each group's figures from get_performance with `adGroups`, not from a SQL aggregate.
- **A period, campaign or launch:** get_performance for totals and trend, with its data freshness line. Pooled totals show where spend sits, not efficiency. A launch read shows how a creative started, not whether it worked.
- **Why a creative worked:** compare similar creatives with and without the feature, never a lone winner's hook or format. Read both sides beside neighbours with enough purchases. If either side is unreadable, underfunded or confounded, the driver is unresolved: state it as a test idea.

## Read once, in one step
Read together:
- the read for the question, scoped to what the person names (account, product, persona, team tags via list_parsed_name_values; dates only when named);
- anything else the answer cites that doesn’t depend on it (creative_performance for the ads it names).

For why a winner won, find its other cuts with find_similar_ads and compare groups with compare_ads_side_by_side. Open get_own_ad_details only to say what an ad shows or says.

## The test of what worked
**A creative WORKED, and is one editors copy, when it beat the ads beside it, then did it again.**
- θ: more purchases than other ads in its ad set, format and week got at their rate. Serving frequency is taken out: purchases against the frequency-matched expectation. An ad cheap only because it is shown repeatedly to a few warm people is not a winner.
- By more than luck at its size, and again on a later window it wasn't found on.
- find_top_performers runs this test. Take ads that held on both windows; one window is a candidate.
- Spend is not the test. A held winner on modest spend counts; a big spender that never beat its neighbours doesn't.

**"Best" is the test, never a leaderboard** sorted by CPA, ROAS or a ratio. That covers "best-performing", "top-performing", "winners", ads to copy and a brief's performance references.
- An explicit per-ad leaderboard first filters to ads with enough spend to judge, with the floor stated from the account's spend.
- Rerun a tiny-spend result rather than publish it with a caveat.
- Below about 20 purchases each, two creatives are too close to call.
- "Show me all ads" lookups and total spend or share sums include all ads.

**Only creatives the test can judge** (enough purchases expected beside neighbours) **support a performance claim,** a brief's reasons included. Low-spend and competitor or library ads appear only as clearly labelled inspiration or language, never proof. On low spend, no CPA, ROAS, score, attention metric or semantic match makes a winner.

**Spend efficiency is a separate question.** Use the scoreboard's spend read for a label's values. For one creative, use creative_performance for spend, purchases and CPA beside creatives with the same offer strength in the same weeks. High spend shows delivery, not efficiency or cause.

**Judge a creative across its deployments,** counting pooled totals once.
- A past winner that no longer runs: creative_performance’s lifetime_vs_neighbours reads its whole life.
- find_top_performers scoped to its ad ids finds it on early weeks and re-judges it on later ones.

## What the answer states
- The answer first. Then each performance anchor with spend, outcome and dates, easy to compare, marked held on both windows or candidate.
- Each figure with its window, each amount with its currency.
- An own-ad row is one deployment. For a creative run as several ads, use its pooled creative* figures and name its other ads.
- Hand-sorted groups: when get_performance returns a breakdown block for them, paste it as their table and type no other table of their figures.
- Semantic matches are examples. Count a label across the account only from a full count (run_sql).
- Every ratio with the two figures it divides:
  - θ: lifetime_neighbour_purchases against lifetime_neighbour_expected_purchases (30 against 20 is 1.50).
  - Account: lifetime_mature_purchases against lifetime_expected_purchases.
  - Offer-peer: lifetime_mature_purchases against lifetime_offer_peer_expected_purchases.
- Thumbstop and hook rate are one figure: 3-second video plays ÷ impressions over video ads, weighted by impressions (get_performance's summary gives it). Give that one number for an average, not per-ad means or medians beside it.
- Neighbour purchases cover only the compared days and go with lifetime_neighbour_amount_spent. Never present them as lifetime purchases or divide lifetime spend by them.
- If nothing relevant held, say so and treat the idea as an unproven hypothesis. Never lower the bar or imply proof.
- Research behind a production brief: give the selection evidence and figures in the reply presenting the brief.

For an account or cohort diagnosis, scores, grouped drill-downs or a label scoreboard, read references/diagnose-performance.md.
