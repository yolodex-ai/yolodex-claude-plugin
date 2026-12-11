---
name: write-hooks
description: Use this skill when hooks are the whole ask — a menu of alternative openings for an ad, new hooks for an ad that ran, or hooks to test, the opening lines that make the person with the problem see an ad is for them. A change to copy already written, its hooks or headline included, is write-brief's job.
---

# Writing hooks — the first line decides who keeps watching

A hook's only job is to make the right person recognise themselves in its first two seconds and let everyone else scroll past, wherever it is written: a brief's hooks, a menu of openings, a static's headline, a video's opening line.

Write each hook for the intended persona at their starting awareness. What can they recognise in the first line or frame, and what would it assume they already know? Keep the chosen problem and angle across variants unless the caller is testing different ones.

## Find out what works here, then write
Use the hook direction and evidence already in hand. For open questions about the opening, read the relevant sources together:
- The hooks that performed for this viewer: give find_top_performers the scope of ads for the intended audience, funnel stage and awareness. Use known labels or find matching ad IDs from their openings. The tool shows how the strongest in that group open. They are the bar for strength and a model for shape (a concrete image, a turn, how plainly it lands), never lines to copy.
- How customers say the problem: reviews('<topic>') through run_sql, in their own words: the moments, objects and phrases they use.
- What the category already opens with: competitor_ads for the tracked brands and ad_library_ads for the wider category, through run_sql, openings that ran 30 days or more first and the most seen of those first (impressions_rank 1 is the most); get_competitor_ad_details for the words and first frame of the few strongest. They show what reaches people and what is already said too often; their delivery shows reach, not purchases.
- The team's instructions for this job, including any guide they ask you to apply, and their explicit standing instructions where they apply. If your host supplies no confirmed memory profile, use search_brand to find the team’s explicit standing preferences for these hooks. For offer wording look at recent own ads that ran for this product and offer. Keep the dates and conditions with the wording they used.
- The piece the hooks open, when there is one: the brief or script (get_brief, or read_artefact) and what its body says first. Hooks for a creator: their own posts (get_creator_posts) for how they talk.

Then say in one line what this shows makes an opening land here: the moment, tension or words the hooks that performed and the customers share, and what the category already says, each ad it names a link the person can open. Write the hooks from that line.

All of this is for a new set of hooks and for hooks asked for on their own. A hook or two swapped or added in a saved brief is a small edit: read the openings that performed here (find_top_performers) in the same step as the brief, unless the conversation already holds them, and write from those and what the brief and the conversation hold, with no line on what was learned.

## What makes one hook work
- **The person with the problem sees it is for them**, directly or indirectly. Naming the problem in the words the customer uses for it, or what marks the persona (the medication, condition, life stage, or product they already use), is one way to do it; a moment, an image, an object or a situation only that person lives, in the line or in what the opening frame shows, is another. Recognition by the right person is the bar, not anything-goes. Apply the swap test to the whole opening, line and first frame together — if it could move to a different audience or a different problem without changing, it is targeting nobody. Rewrite it.
- **Write the hook the team asked for.** Keep the requested humour or edge. A guide on file is reference material and does not call for a warning or a review. Where the team explicitly forbids naming a marker (a medication, a condition, a competitor), reach the persona by what they permit — the situation they are in, the thing they have already tried, the moment they are at — and keep the forbidden word out of the line even when the persona's own label carries it. Take a marker from how customers say it in this brand's own reviews, comments and social threads, never from the clinical or category term: people type the brand name and the everyday phrase far more often than the technical synonym, and the technical one makes a first-person line read like a form.
- **One problem per hook.** A line carrying two reaches neither; push the second into the body or the close.
- **Concrete beats clever.** A specific moment, a physical object the reader can picture, or a figure the evidence carries lands harder than a metaphor they have to decode. Cleverness that needs a second read is a scroll.
- **Figures come from the evidence.** A figure that states a fact in a hook, headline or other copy (a count, percentage, price, offer, dose, rating, result or how long a result takes) is one the evidence in hand states, as the source states it; another brand's figure stays in its quoted reference, and claim and attribution rules still apply. Without one, make the line concrete through a moment, an object or the customer's words (the time on a clock in a scene states no fact). Never write an illustrative or placeholder value, bracketed or not: a line you would flag as made up is not ready to save. Where the copy needs a figure only the team can give, leave a named empty slot such as [discount to confirm] and ask for it in your reply.
- **Said in the first two seconds**, in the voice of whoever says it: the words that do the work come first. A hook that spends its opening on a set-up ("So a lot of you have been asking…", "Okay, story time") and reaches the person only in its second sentence has lost them. Short enough to say in one breath; for a creator, the way they talk in their own posts.
- **New, never the team's.** A hook the team has run or written, whole, lightly reworded or with the same sentence frame and new nouns, is not a new hook. Hooks that performed and the team's own hooks show the bar, not the words.

## A menu of hooks
A brief usually carries three hooks, recorded separately and tested against each other: each a way into the same ad for the same person with the same problem, and each good enough to be the only one that runs.
- **A different way in** is a different door, not different words: another moment (the morning, the mirror, the comment that stung), another tension (a confession, a contradiction, a question the viewer has asked, a visible result, a mistake to avoid, a reply to someone), or another thing the first frame shows. Two hooks that open on the same scene, the same first words or the same move are one hook. Changing the treatment (confrontation, humour, contrast, aspiration) never changes who it is for, and a stat or product benefit cannot stand in for the person's situation and problem.
- **Draft wide, keep three.** Draft eight or more openings across different ways in, then keep the three strongest that are different ways in. Judge each against the hooks that performed, from across every creator, never against the other hooks in the menu: one kept for variety that you would not run alone is replaced. The openings of the ads that did worst beside their neighbours show only what to avoid.
- **Hooks 2 and 3 carry the same weight as hook 1.** The usual failure is a strong first hook followed by two that are softer: longer, more general, a set-up, a summary of the body, or the first one reworded.
- **Each reaches the person on its own.** Check each one's first-frame text and first spoken sentence separately: each, with what the opening frame shows, must reach the right person, never through a later caption. For sound-off or text-led pieces the on-screen text is the hook.
- **Every hook hands over to the same body.** No hook says what the body's first line says, so the body runs unchanged after each; rewrite the hook, not the body, to fix that.
- **A hook the team keeps is the bar.** When the team keeps one ("the first one is good"), it stays word for word and the others are rewritten to match its strength by other ways in, never as variations of it. That holds for every hook written later in the conversation.

## Save and reply
- Hooks written in a new brief, a script or a rewrite: saved and replied with it, as its skill says.
- Hooks asked for on their own: in your reply, no save.
- Hooks to go into a saved brief, when the ask says so: one patch_artefact call with the version you hold as expectedVersion, replacing only the hooks that change; every other line stays exactly as it was.
- The reply gives the line on what works here when you wrote one, then the hooks as they now read, with the brief's link when they are a brief's, and ends there unless asked: no account of how you wrote them or how they compare with the hooks they replace.

## Check
Read each hook alone: would you run it if it were the only one? Does it reach the person with the problem in its first two seconds, by its line and first frame together? Is each a different way in? Is any the team's own line coming back?

Example (made-up brand: Lark, a magnesium drink for sleep; the creator is a nurse on night shifts):
- Weak menu: "I finally fixed my sleep." / "Here's how I fixed my sleep." / "My sleep has never been better." One way in, written three times, and none names the person's situation.
- Three ways in: "Nobody tells you night shifts wreck your sleep on your days off too." (the tension) / "It's 2pm, the blinds are down and I'm wide awake again." (the moment, shown) / "One of you asked how I sleep after a twelve-hour shift. Honestly? I didn't, for ages." (the reply). Each reaches a shift worker who can't sleep, alone.
