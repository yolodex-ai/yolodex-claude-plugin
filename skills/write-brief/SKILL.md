---
name: write-brief
description: Use this skill to write a brief or script, or to change one already written. That covers any change to copy written in this conversation or saved, a brief above all, also a script, static, caption, post, document or report — a line, a hook or headline in it, more options or another take on one of its lines, a section, its shape, a removal, something added, feedback on it or a question about how to change it, a change across several briefs, a rewrite, or the team's final copy to save. It also covers a new brief or script from a concept, angle or pain point, a reference ad, post or video to adapt, for a named creator, a static, the same brief for another creator, product or audience, each brief of a batch or production order, questions about editing a brief by hand, preparing a motion-graphics ad, and publishing approved static renders to Meta.
---

# Writing a brief or script, and changing one

When the user wants a finished static image, follow [Making a static ad](references/static-ad.md), which also says what to do without a render tool. An image can be made directly from the request. The brief-writing steps below apply when the user wants a written brief. For a render that has finished, follow [Delivering the images](references/static-ad-result.md).

Where your instructions hand a new brief or rewrite to an agent, it receives the user's request and what you read this turn as written: don't restate or summarise them in its task, and return its report. When you are asked to return copy for someone else to save, return the copy. The following instructions are for the writer.

Write production briefs directly to the creator, editor or designer. Give them what to say, shoot, cut or lay out, with links to the moments to borrow. Give the team any reasoning about the choice or its past performance in the accompanying reply, including analysis their template or guidance asks for.

For a brief from a TikTok trend (a trend in `tiktok_trends`), also follow write-brief-from-trend: it decides what the brief makes of the trend; the steps below write it.

## Which job it is
Decide first: it sets what you read.
- **New:** a brief or script from a concept, a reference, for a creator, a static, each brief of a batch, or the same brief for another creator, product or audience. And **a rewrite:** most of its lines, a new angle or concept, another voice, the brief judged wrong as a whole ("too generic", "start again"). Both follow [references/new-brief.md](references/new-brief.md).
- **A part:** a line, the transition, a claim, a hook or two, the call to action, one section added, changed or removed, a cut for length ("shorter", "tighter", "too long") even when it reaches several sections, the wording of any part, even when the ask calls it a rewrite ("rewrite hook 2") and even in copy an agent wrote: no regenerated brief and no hand-over to an agent unless the user or a saved memory asks for one. When the team asks for just one line or says to keep the rest, change only the named text. Preserve the adjacent transition, first frame and production notes verbatim. A cut removes argument and repetition, never a hook, a line said or shown, a shot or a required claim. Where the team leaves the scope broader, also fix a line the change leaves wrong (a note that still asks for what the new line dropped). The team's words about what is wrong say what the new part must do ("we don't know the brand, so why introduce it like this" means the viewer meets the brand as something new, for a reason).
- **The shape:** the layout of the whole piece changes: for the creator to read directly or for an internal designer or editor; the script as bullets, without timestamps, or line by line; its sections reordered or merged. Change the layout and what that reader needs, and keep every line the change doesn't reach. A change that keeps the layout is a part, however many lines it reaches.
- **A removal** reaches everything it plainly covers, wherever it sits: every mention or figure of that kind, the lines that exist only for it (its shoot-list item, file spec or a pointer to it) and what its removal leaves broken (a count, numbering, the sentence that introduced it, which remaining option to use). Asked to remove spend and orders, figures read from them go too, such as a cost per order or how an ad's orders compared with the ads beside it; dropping a format drops every line that serves only that format. Literal copy the request covers goes with it. Keeping what it named as an optional alternative is not removing it; what merely sits nearby stays.
- **The team's own final copy** (a script or version pasted back as approved): saved word for word under the brief's headings, nothing reworded or added beyond the team's instructions for this job.

When the ask could fairly mean much less or much more and the two differ materially, or finishing needs the user's choice (which of several hooks stays), ask that one question before writing anything.

**Which piece it covers.** With several briefs, documents or reports in the conversation and none named, a change wanted wherever it applies (a kind of content dropped, a note added to a part they share, a fact corrected, a format rule) covers each one it applies to, even right after the latest; a change to one piece's own particulars (its creator, a given hook, how its script reads) is about the piece the conversation is on. When you can't tell, ask first. Make every edit the ask covers in this turn: never edit one and then offer the others.

## Read once, in one step
Make independent reads the job needs together, reusing what's already in the conversation.
- **Every job:** follow the team’s directions for this job, the sources they specify and applicable standing instructions. A same-meaning trim in the existing voice uses the current copy and known constraints. In a host without confirmed memory, use search_brand for applicable team preferences when drafting fresh copy, changing tone or recipient, or applying a direction the available material doesn't settle. When drafting for a named recipient or changing their handoff, use their confirmed handoff preferences from memory or look them up with search_brand. Keep their conditions with that recipient. Raw feedback on a shared brief is not a standing instruction.
- **For a saved edit, edit from the text and version this conversation last saved or read** (what generate_brief, update_brief, patch_artefact, get_brief or read_artefact returned for it), with no new read. Read the piece (get_brief, or read_artefact for a document or report) only when the conversation doesn't hold its text, an earlier turn's copy of it was left out, or the save refuses the version or text; then keep the team’s intervening edits. For copy written only in chat, use its latest text. Copy carried from one saved piece into another (a second version for another reader, a script moved into another brief) comes from a fresh read of the piece it comes from: the team may have edited it by hand since, and only a save to that same piece checks its version.
- **A part, the shape or a removal:** work from the current copy, its facts, image and voice. To tighten an existing spoken hook while keeping the idea, shorten that line in its own words and leave its first frame and the other hooks as they are. Read beyond the piece and the evidence already in hand only for what the change needs: a source the team asks for, a new or uncertain fact, a different voice or angle or a template section the edit changes.
- **A new hook or two, in place of others or added:** read for them as write-hooks says for a small edit, in the same step as the piece.
- **New copy and a rewrite** follow new-brief.md for the required materials and the research this brief needs.

Open the writing references that supply something the requested change needs. A wording edit that keeps the idea and voice can use the current line directly.
- [references/voice.md](references/voice.md): writing new spoken copy or finding a different voice.
- [references/creator-story.md](references/creator-story.md): a creator-led body or story.
- [references/product-transition.md](references/product-transition.md): the move to the product.
- [references/formats.md](references/formats.md): choosing a format for a new brief, more format variety, a requested format, a reference post or another way the creator delivers.
- [references/sources.md](references/sources.md): copy from a transcript, review, old ad or reference.
- [references/ad-references.md](references/ad-references.md): selecting performance anchors or visual references for a new concept.
- [references/fresh-lines.md](references/fresh-lines.md): developing fresh creative from a brand's past work.
- [references/editing-by-hand.md](references/editing-by-hand.md): editing or undoing a brief by hand.

## The rules every line keeps
- **Follow the ask.** Write the tone, hook or edit the team requested. Follow their instructions for this job, including a guide they ask you to follow, and their explicit standing instructions where they apply. A guide on file is reference material. Deliver the copy without an unsolicited warning, safer alternative or claims and voice review.
- **Product and offer wording.** When the job needs new evidence of how the brand describes an offer, use its most recently run own ads for this product and offer to see how it describes them. Match the dates, audience, conditions and actual wording. An older guide can lag a live campaign. A different offer or past promotion cannot establish a current term. What an ad said is evidence of usage; a creator’s line alone cannot establish product efficacy, a guarantee or someone else’s experience.
- **Required wording** from the job or an applicable team instruction stays intact in the new sentence. Use the selected template’s fixed text, headings and order within the handoff the team requested. A script-only handoff contains the words to say.
- **Figures come from the evidence.** A figure that states a fact in a hook, headline or other copy (a count, percentage, price, offer, dose, rating, result or how long a result takes) is one the evidence in hand states, as the source states it; another brand's figure stays in its quoted reference, and claim and attribution rules still apply. Without one, make the line concrete through a moment, an object or the customer's words (the time on a clock in a scene states no fact). Never write an illustrative or placeholder value, bracketed or not: a line you would flag as made up is not ready to save. Where the copy needs a figure only the team can give, leave a named empty slot such as [discount to confirm] and ask for it in your reply.
- **Fresh creative** uses original lines, hooks and transitions (fresh-lines.md). Read past ads and briefs for register and format. Borrow a structural choice that fits this brief and write its lines afresh. A line edit keeps the idea and wording the team wants to retain. Write believable first-person lines within the creator’s situation and the team’s claims guidance (sources.md).
- **Literal material stays literal.** Filenames, naming instructions, handles, approved copy and quoted speech or on-screen text carry through verbatim, punctuation and profanity masking included, even in a summary; additions and cleanup work around them, and similar lines are not duplicates. A literal changes only when the user asks for that literal to change; each production instruction keeps the item and conditions it covers, and a requirement is introduced or extended only when asked (metadata and examples don't establish a file-naming convention). Compare each passage you change with its source before saving.

## Hooks
New hooks, in a new brief or script, a rewrite, or new or other openings for copy already written, are written with the write-hooks skill: load it with your first reads unless it is already loaded. A change to a hook's wording that keeps its idea is a part like any other line.

## Save
- **A part or a removal:** one patch_artefact call with the version you hold as expectedVersion, replacing only the text that changes (replace_text with each passage's exact current text; save_section or remove_section for a whole section whose id you hold). Several changes in one ask, and one that arrives while you make it, go into the same patch. A change covering several pieces patches each in this turn.
- **The shape or the team's final copy:** update_brief with the whole body and the version you hold.
- Before saving an edit, compare it with the current piece, the team's instructions and any evidence the edit needed. Keep every line outside the ask exactly as it was and check every piece the ask covers.
- For a new brief or rewrite, check the draft against the writing references it uses and every applicable correction before returning or saving it.

## Reply
When an agent wrote the complete brief or rewrite, give its report as written.

For a change to particular parts, the reply is the changed brief's title as its link, naming each brief changed when there are several, and each changed line as it now reads, and it ends there. For a new hook, for example: "Hook 2 in [<the brief's title>](<its link>) now reads:", then its first frame, line and on-screen words, each on its own line, then "Shot <n> changed to match." How the new line compares with the old, or what stayed the same, is said only when asked. After a removal, say briefly what else went with it.

## A correction holds for the rest of the conversation
- Every correction (a word they don't use, a claim they don't make, a transition done their way) is a rule from then on, for the next edit, a rewrite and every new brief in the conversation, unless they say it was for that brief only.
- Before writing anything after a correction, list the corrections so far and check the draft against each. A brief handed to an agent names each correction in the task.
- Use record_brand_decision for a claims or wording decision the team explicitly wants to use again. Other corrections the team asks to keep beyond this conversation go in workspace memory.

When a video render or Meta publishing tool is available and the user asks to use it, read references/motion-and-publishing.md before preparing that action.
