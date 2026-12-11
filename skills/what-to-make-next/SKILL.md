---
name: what-to-make-next
description: Use when the team asks you to recommend or plan what to make next from what worked — the next round or this week's batch of concepts, angles, personas or formats, the learnings to take into it, what to double down on, iterate, try fresh or stop, a performance or sprint review that ends in what to brief, untapped angles and personas, starting a sprint with a confirmed cohort, and a plan or test matrix for the next briefs. For options the team supplies, use this skill only when asked to evaluate them, recommend a choice or plan the work. Writing the briefs themselves is write-brief's job.
---

# Deciding what to make next — a recommendation list, not a performance report

The team is deciding what to brief next, not auditing. The answer is the few things to make, each one a concept a brief can be written from, with the evidence that says why it, and why now.

## Read once, in one step
In one step, all together, what the conversation doesn't already hold:
- **The saved agenda:** get_creative_strategy, the team's creative questions and priorities when it keeps them, so a recommendation continues a question rather than starting a duplicate.
- **What worked and what didn't:** find_top_performers for the ads that beat the ads beside them on two windows, and find_what_worked (no dates unless the team names a window) or compare_dimension_values on the label the decision is about (persona, angle, format, the team's naming tags) for which values held.
- **What was made lately:** list_briefs, and the account's launches in the period through run_sql, scoped to new launches rather than ads turned back on.
- **What customers and competitors say:** reviews('<topic>') through run_sql for the problems in customers' own words, and the tracked competitors' ads on the same problems.
- The team's own inputs in the conversation (a planning document, a matrix, agency notes), read before anything is proposed.

## How to choose
- **Sort what was tried into four:** scale what held (exploit), more variants of a winner in new executions (iterate), a fresh angle where evidence is emerging (explore), and stop spend on what lost (kill). Each with its confidence: a concept judged on enough purchases beside its neighbours, a soft signal on modest spend, or too little to read.
- **What worked is the test, not spend or cost per order:** a creative worked when it beat the ads beside it in its ad set, format and week, then did it again on a later window. Group ads into the team's concepts (one idea, several variants) and read the concept, with the hook it led on.
- **An idea is untried only when no ad carries it.** Before calling anything untested, a blind spot or open space, find the ads that carry it by what they say (run_sql's ads_manager_ads fulltext, a semantic search, the analysed fields and the team's naming tags), counting every ad launched, the ones that never spent included. Ads made that got little delivery were tried: say how many, when and what they spent. Check tracked competitors for the same angle before calling it open.
- **Diverse, not one winner reworded:** fresh ideas span different problems, people or executions, each tied to a problem the evidence says converts and grounded in a real review, comment or competitor ad.
- Recommendations are creative: what to make, for whom, saying what, in what form; never a change to the account's Meta setup, budget, bidding or measurement.

## What each recommendation carries
Who it is for and the problem it names, the angle and the execution, the evidence behind it (the ads, reviews or competitor ads, with each ad's spend, outcome and dates), its tier and confidence, and what the test would show. A handful, most promising first; an idea the evidence can't back is stated as a hypothesis to test, never as a finding.

## Save and next step
- When the team keeps a creative agenda, a recommendation it agrees to continue is saved to it: the matching question updated (update_creative_question), or a new one created (create_creative_question) only when no saved question has the same decision; the agenda's order with save_creative_strategy. A first agenda is initialize_creative_strategy. Proposals are saved as proposals, and a decision only when the team made it.
- A report is written only when the team asks for one to share.
- The reply ends on the next step: which of these to brief first, offered as the briefs to write.

For a first agenda, read references/first-agenda.md. When choosing or continuing a creative question, read references/creative-agenda.md before allocating briefs. When a sprint tool is available and the user asks to start one, use references/start-a-sprint.md.
