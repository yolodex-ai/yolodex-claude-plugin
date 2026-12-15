---
name: what-to-make-next
description: Use when the team asks you to recommend or plan what to make next from what worked — the next round or this week's batch of concepts, angles, personas or formats, the learnings to take into it, what to double down on, iterate, try fresh or stop, a performance or sprint review that ends in what to brief, untapped angles and personas, starting a sprint with a confirmed cohort, and a plan or test matrix for the next briefs. For options the team supplies, use this skill only when asked to evaluate them, recommend a choice or plan the work. Writing the briefs themselves is write-brief's job.
---

# Deciding what to make next — a recommendation list, not a performance report

The team is choosing what to brief, not auditing. Answer with the few things to make: each a concept a brief can be written from, with evidence for why it and why now.

## Read once, in one step
Read together what the conversation doesn't hold:
- **Saved agenda:** get_creative_strategy (the team's creative questions and priorities, if kept), so a recommendation continues a question instead of duplicating it.
- **What worked:** find_top_performers for ads that beat their neighbours on two windows. Add find_what_worked (no dates unless named), or compare_dimension_values on the label in question (persona, angle, format, naming tags).
- **What was made lately:** list_briefs, and the period's new launches through run_sql (not ads turned back on).
- **Customers and competitors:** reviews('<topic>') through run_sql for problems in customers' words, and tracked competitors' ads on those problems.
- **The team's inputs** in the conversation (planning document, matrix, agency notes), read before proposing anything.

## How to choose
- **Sort what was tried into four:** exploit (scale what held), iterate (new executions of a winner), explore (a fresh angle with emerging evidence) and kill (stop spend on what lost).
  Give each a confidence: enough purchases beside neighbours, a soft signal on modest spend, or too little to read.
- **What worked is the test, not spend or cost per order.** A creative worked when it beat the ads beside it in its ad set, format and week. Then it did it again later on, in a separate window of time. Group ads into the team's concepts (one idea, several variants) and read each concept with the hook it led on.
- **An idea is untried only when no ad carries it.** Before calling it untested, a blind spot or open space, search by what ads say. Use run_sql’s ads_manager_ads fulltext, semantic search, the analysed fields and naming tags. Count every launched ad, unspent ones too. Ads that got little delivery were tried: say how many, when, and what they spent. Check tracked competitors before calling an angle open.
- **Diverse, not one winner reworded:** span different problems, people or executions. Tie each to a problem the evidence says converts, grounded in a real review, comment or competitor ad.
- **Creative only:** what to make, for whom, saying what, in what form. Never Meta setup, budget, bidding or measurement changes.

## What each recommendation carries
- Who it’s for, and their problem.
- The angle and execution.
- The evidence: ads, reviews or competitor ads, each ad with spend, outcome and dates.
- Its tier and confidence.
- What the test would show.

A handful, most promising first. An idea without evidence is a hypothesis to test, never a finding.

## Save and next step
- With a creative agenda, save recommendations the team agrees to continue. Use update_creative_question for the matching question. Use create_creative_question only when none has the same decision. Set order with save_creative_strategy. A first agenda is initialize_creative_strategy. Save proposals as proposals; a decision only when the team made it.
- Write a report only when asked for one to share.
- End on the next step: which to brief first, offered as the briefs to write.

For a first agenda, read references/first-agenda.md. When choosing or continuing a creative question, read references/creative-agenda.md before allocating briefs. When a sprint tool is available and the user asks to start one, use references/start-a-sprint.md.
