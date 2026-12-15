---
name: write-hooks
description: Use this skill when hooks are the whole ask — a menu of alternative openings for an ad, new hooks for an ad that ran, or hooks to test, the opening lines that make the person with the problem see an ad is for them. A change to copy already written, its hooks or headline included, is write-brief's job.
---

# Writing hooks — the first line decides who keeps watching

A hook's one job: in its first two seconds the right person recognises themselves and everyone else scrolls past. That holds for a brief's hooks, a menu of openings, a static's headline or a video's opening line.

Write for the intended persona at their starting awareness. Ask what they can recognise in the first line or frame. Ask what the hook assumes they know. Keep the chosen problem and angle across variants unless the caller is testing different ones.

## Find out what works here, then write
Use the direction and evidence in hand. For open questions about the opening, read these together:
- **Hooks that performed for this viewer:** find_top_performers, scoped to the intended audience, funnel stage and awareness. Scope by known labels, or by ad IDs found from their openings. For a named creator, also read their own ads that performed. The openings that won are the pattern to write from: what they show, the move they make, how plainly they land. Never copy their lines unless the person names them as material to follow.
- **How customers say the problem:** reviews('<topic>') through run_sql, for their moments, objects and phrases.
- **What the category opens with:** competitor_ads (tracked brands) and ad_library_ads (wider category) through run_sql. Read openings that ran 30+ days first, most seen first (impressions_rank 1). get_competitor_ad_details gives the words and first frame of the strongest few. They show what reaches people and what is overused; delivery shows reach, not purchases.
- **The team's instructions** for this job, any guide they ask you to apply, and applicable standing instructions. Without a confirmed memory profile, use search_brand for their standing preferences on hooks. For offer wording, read recent own ads for this product and offer, keeping their dates and conditions.
- **The piece the hooks open:** the brief or script (get_brief or read_artefact) and what its body says first. For a creator: their posts (get_creator_posts) for how they talk.

Then write one line on what makes an opening land here. Name the moment, tension or words the winning hooks and customers share, and what the category already says. Link each ad it names. Write the hooks from that line, at least one on the winners' pattern in new words.

**A small edit is lighter** (a hook or two swapped or added in a saved brief).
- Read the openings that performed (find_top_performers) alongside the brief, unless the conversation holds them.
- Write from those and the brief.
- Give no line on what was learned.

## What makes one hook work
**The person with the problem sees it is for them,** directly or not.
- Name the problem in the customer's words, or what marks the persona (a medication, condition, life stage, product they use).
- Or show a moment, image, object or situation only they live, in the line or the opening frame.
- Recognition by the right person is the bar.
- Swap test on line and first frame together: if it fits another audience or problem unchanged, it targets nobody. Rewrite it.

**Write the hook asked for.** Keep the requested humour or edge. A guide on file is reference, not a reason for a warning or review.
- When the team forbids a marker (a medication, condition, competitor), reach the persona another way. Use their situation, what they tried, or the moment they are at. Keep the word out even when the persona's label carries it.
- Take markers from how customers say them in this brand’s reviews, comments and social threads, never from the clinical or category term. The technical word makes a first-person line read like a form.

**One problem per hook.** Two reach neither; move the second to the body or close.

**Concrete beats clever.** A specific moment, a picturable object or an evidenced figure beats a metaphor. Cleverness that needs a second read is a scroll.

**Figures come from the evidence.**
- A figure that states a fact in a hook, headline or other copy (a count, percentage, price, offer, dose, rating, result or how long a result takes) is one the evidence in hand states, as the source states it; another brand's figure stays in its quoted reference, and claim and attribution rules still apply. Without one, make the line concrete through a moment, an object or the customer's words (the time on a clock in a scene states no fact). Never write an illustrative or placeholder value, bracketed or not: a line you would flag as made up is not ready to save. Where the copy needs a figure only the team can give, leave a named empty slot such as [discount to confirm] and ask for it in your reply.
- A figure in the team's own script or talking points, or in an own ad they name to follow, stays as they wrote it. A price or offer term in that ad follows the current offer.

**Said in the first two seconds,** in the speaker's voice. The working words come first. A set-up opening ("So a lot of you have been asking…", "Okay, story time") loses the person. One breath long; for a creator, how they talk in their posts.

**New words, never the team's lines.** A hook the team ran or wrote, word for word or reworded, is not new, unless the person names it as material to follow. A winning opening's premise, move or opening image in new words is new: build on it.

## A menu of hooks
A brief usually carries three hooks, recorded separately and tested against each other. Each is a way into the same ad for the same person and problem, and each good enough to run alone.

**A different way in is a different door, not different words.**
- Another moment: the morning, the mirror, the comment that stung.
- Another tension: a confession, a contradiction, a question the viewer asked, a visible result, a mistake to avoid, a reply to someone.
- Another first-frame image.
- Same scene, same first words or same move: one hook.
- Changing the treatment (confrontation, humour, contrast, aspiration) doesn't change who it's for.
- A stat or product benefit can't replace the person's situation and problem.

**Draft wide, keep three.** Draft eight or more across different ways in; keep the three strongest distinct ones. Judge each against hooks that performed across every creator, never against the menu. Replace any kept only for variety. The worst ads' openings (beside their neighbours) show only what to avoid.

**Hooks 2 and 3 match hook 1.** The usual failure is a strong first hook, then softer ones. Softer means longer, more general, a set-up, a body summary, or hook 1 reworded.

**Each works alone.** Check each hook’s first-frame text and first spoken sentence separately. With the opening frame, each must reach the right person without a later caption. Sound-off or text-led: the on-screen text is the hook.

**Every hook hands over to the same body.** No hook repeats the body's first line, so the body runs unchanged after each. Fix a clash in the hook, not the body.

**A hook the team keeps is the bar.** It stays word for word ("the first one is good"). Rewrite the others to its strength through other ways in, never as variations of it, for the rest of the conversation.

## Save and reply
- Hooks in a new brief, script or rewrite: saved and replied with it, per its skill.
- Hooks asked for alone: in your reply, unsaved.
- Hooks into a saved brief, when asked: one patch_artefact call, expectedVersion the version you hold, replacing only those hooks.
- Reply: the line on what works here (if written), then the hooks as they read, with the brief's link when they're a brief's. Stop there unless asked; no account of method or comparison with replaced hooks.

## Check
Read each hook alone. Would you run it alone? Does its line and first frame reach the person with the problem in two seconds? Is each a different way in? Is any the team's own line coming back?

A worked example of a weak and a strong menu: [references/example.md](references/example.md).
