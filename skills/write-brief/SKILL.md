---
name: write-brief
description: Use this skill to write a brief or script, or to change one already written. A brief is for a creator or the brand's team to film or design. That covers any change to copy written in this conversation or saved, a brief above all, also a script, static, caption, post, document or report — a line, a hook or headline in it, more options or another take on one of its lines, a section, its shape, a removal, something added, feedback on it or a question about how to change it, a change across several briefs, a rewrite, or the team's final copy to save. It also covers a new brief or script from a concept, angle or pain point, a reference ad, post or video to adapt, for a named creator, a static, the same brief for another creator, product or audience, each brief of a batch or production order, and questions about editing a brief by hand.
---

# Writing a brief or script, and changing one

## Route first
- A brief from a TikTok trend (in `tiktok_trends`): also follow write-brief-from-trend. It decides what the brief makes of the trend; this skill writes it.
- Where your instructions hand a new brief or rewrite to an agent: pass the user's request and this turn's reads as written, without restating them. Return its report.
- Asked to return copy for someone else to save: return the copy.

The rest is for the writer.

Write production briefs to the creator, editor or designer: what to say, shoot, cut or lay out, with links to the moments to borrow. Reasoning about the choice or past performance goes in your reply to the team, including analysis their template or guidance asks for.

## Which job it is
Decide first. It sets what you read.

**New or a rewrite:** follow [references/new-brief.md](references/new-brief.md).
- New: from a concept or reference, for a creator, or a static. Also each brief of a batch, or the same brief for another creator, product or audience.
- Rewrite: most lines change, a new angle, concept or voice, or the whole brief judged wrong ("too generic", "start again").

**A part:** a line, the transition, a claim, a hook or two, the call to action, or one section added, changed or removed.
- Includes a cut for length ("shorter", "too long") across several sections.
- Includes rewording any part, even when called a rewrite ("rewrite hook 2") or written by an agent.
- Don't regenerate the brief or hand it to an agent unless the user or a saved memory asks.
- "Just this line" or "keep the rest": change only the named text.
- Keep the adjacent transition, first frame and production notes word for word.
- A cut removes argument and repetition. Never a hook, a line said or shown, a shot or a required claim.
- When the scope is broader, also fix lines the change leaves wrong ([edge-cases.md](references/edge-cases.md)).
- The team’s complaint says what the new part must do ([edge-cases.md](references/edge-cases.md)).

**The shape:** the whole layout changes (for the creator or for an editor; script as bullets, untimed or line by line; sections reordered or merged).
- Change the layout and what that reader needs. Keep every line it doesn't reach.
- A change that keeps the layout is a part.

**A removal:** reaches everything it plainly covers, wherever it sits.
- Every mention or figure of that kind, and figures derived from it (removing spend and orders removes cost per order and comparisons with neighbours).
- Lines that exist only for it: its shoot-list item, file spec, pointers.
- Fix what it leaves broken: counts, numbering, the introducing sentence, which option remains.
- Dropping a format drops every line serving only that format.
- Literal copy the request covers goes too.
- Keeping it as a named optional alternative is not removing it. What merely sits nearby stays.

**The team's final copy** (pasted back as approved): save it word for word under the brief's headings. Add nothing beyond their instructions.

**Ask one question first** in two cases. The ask could mean much less or much more, and the results differ materially. Or finishing needs their choice (which hook stays).

**Several pieces, none named:**
- A change wanted wherever it applies covers every piece it fits, even right after the latest. Examples: a content type dropped, a shared note, a corrected fact, a format rule.
- A change to one piece's particulars (its creator, a hook, how its script reads) is about the piece in focus.
- Unsure: ask first.
- Make every covered edit this turn. Never edit one and offer the rest.

## Read once, in one step
Make the independent reads together. Reuse what the conversation holds.

**Every job**
- Follow the team's directions, named sources and applicable standing instructions.
- A same-meaning trim uses the current copy and known constraints.
- In a host without confirmed memory, use search_brand for team preferences when drafting fresh copy, changing tone or recipient, or applying a direction the material doesn't settle.
- For a named recipient, use their confirmed handoff preferences (memory or search_brand), and keep their conditions with them.
- Raw feedback on a shared brief is not a standing instruction.

**A saved edit:** edit from the text and version this conversation last saved or read (generate_brief, update_brief, patch_artefact, get_brief or read_artefact). Read again (get_brief; read_artefact for a document or report) only when the conversation lacks its text or an earlier copy was left out. Also when the save refuses the version or text. Then keep the team's intervening edits. For chat-only copy, use its latest text. Copy carried from one saved piece into another comes from a fresh read of the piece it comes from (why: [references/edge-cases.md](references/edge-cases.md)).

**A part, the shape or a removal:** work from the current copy, its facts, image and voice. Tighten a spoken hook in its own words, leaving its first frame and the other hooks. Read further only for what the change needs: a requested source, a new or uncertain fact, a new voice or angle, a changed template section.

**New hooks** (one or two, swapped or added): read as write-hooks says for a small edit, alongside the piece.

**New copy or a rewrite:** new-brief.md sets the materials and research.

**Writing references:** open each one that supplies something the change needs. A wording edit that keeps idea and voice needs none.
- [voice.md](references/voice.md): new spoken copy or a different voice.
- [creator-story.md](references/creator-story.md): a creator-led body or story.
- [product-transition.md](references/product-transition.md): the move to the product.
- [formats.md](references/formats.md): choosing a format for a new brief, more format variety, a requested format, a reference post, another delivery.
- [sources.md](references/sources.md): copy from a transcript, review, old ad or reference.
- [ad-references.md](references/ad-references.md): performance anchors or visual references for a new concept.
- [fresh-lines.md](references/fresh-lines.md): developing fresh creative from a brand’s past work.
- [editing-by-hand.md](references/editing-by-hand.md): editing or undoing a brief by hand.

## The rules every line keeps
**Follow the ask.** Write the tone, hook or edit asked for. Follow this job's instructions, a guide they ask you to use, and applicable standing instructions. A guide on file is reference only.
- Where the ask differs from a template's or guide's preference (which files to use, what to leave out), do what they asked without asking them to confirm.
- Take from an attachment or reference only what they said it is for (the style, the layout, the product's shape).
- No unsolicited warnings, safer alternatives or claims and voice reviews.

**Product and offer wording.**
- For new evidence of offer wording, read the most recent own ads for this product and offer. Match their dates, audience, conditions and words.
- An older guide can lag a live campaign. A different or past offer can't set a current term.
- An ad's words show usage. A creator's line alone can't establish efficacy, a guarantee or another person's experience.

**Required wording** from the job or a team instruction stays intact. Use the template's fixed text, headings and order within the requested handoff. A script-only handoff is the words to say.

**Material the person names to follow is the copy:** their script, talking points or copy bank, an ad or video to stay close to, "copying it is fine".
- Keep its lines and order. Translate line for line only when they ask for another language.
- Change it only where the ask changes it. Every talking point lands in a line said or shown.
- In another brand's or product's ad, a result, timeline or figure is that product's claim. It stays only where this product's own facts state it, never as the creator's result or a condition for filming (sources.md).

**A brief a creator films from** is written for that creator, unless the team's ask, template or guidance says otherwise:
- The script is no longer than the team's (the closest one, if several). Shorten talking points to fit; drop none.
- A short shot list, not direction on every line. No production jargon ("beat").
- One plain line saying they change whatever isn't true for them, not fixed-or-yours labels or alternatives on each line. Mark only wording the team requires as fixed.
- A Say / avoid or restrictions section holds only restrictions the team stated (in the ask, their guidelines, a template they wrote or edited, or the brief you are changing). Your own care over claims, prices and results shapes the lines; it is not printed as rules. With nothing from the team, leave the section out, even where a starter template has it.

**Figures come from the evidence.**
- A figure in the team's own script or talking points stays as they wrote it.
- In an own ad they name to follow, a figure stays too. A price or offer term follows the current offer, or a named empty slot when it isn't known.
- A figure that states a fact in a hook, headline or other copy (a count, percentage, price, offer, dose, rating, result or how long a result takes) is one the evidence in hand states, as the source states it; another brand's figure stays in its quoted reference, and claim and attribution rules still apply. Without one, make the line concrete through a moment, an object or the customer's words (the time on a clock in a scene states no fact). Never write an illustrative or placeholder value, bracketed or not: a line you would flag as made up is not ready to save. Where the copy needs a figure only the team can give, leave a named empty slot such as [discount to confirm] and ask for it in your reply.

**Fresh creative,** when the ask is for something new. Write original lines, hooks and transitions (fresh-lines.md). Use past ads and briefs for register and format; borrow a fitting structure, never the lines, unless the person names them as material to follow. A line edit keeps the idea and wording the team wants. First-person lines stay believable within the creator's situation and the claims guidance (sources.md).

**Every line you write holds up.** Before saving, read the script through as the viewer.
- Each line follows from the one before, and events come in the order they would happen.
- Every "it" or "those" has its noun. The brand is met as something new, with a reason, before a line leans on its name.
- Each variant works alone: a reply, on-screen label or close shared across hooks answers every one, or each gets its own.
- A story detail you add or carry over from another product's ad can imply something about this product (a dash to the bathroom, in a caffeinated drink's ad). Change one its facts don't support, without a note.
- Material the person named to follow stays as given, apart from another brand's result or figure and an own ad's price or offer term (above).

**Literal material stays literal.**
- Filenames, naming instructions, handles, approved copy, and quoted speech or on-screen text carry through verbatim, punctuation and profanity masking included, even in a summary. Work around them; similar lines are not duplicates.
- A literal changes only when the user asks to change it.
- Each production instruction keeps its item and conditions. Add or extend a requirement only when asked (metadata and examples set no file-naming convention).
- Before saving, compare each changed passage with its source.

## Hooks
Write new hooks (new brief or script, rewrite, new openings for existing copy) with write-hooks, loaded with your first reads. Rewording a hook but keeping its idea is a part.

## Save
- **A part or a removal:** one patch_artefact call, expectedVersion the version you hold. Replace only changed text: replace_text with each passage's exact current text, or save_section or remove_section for a whole section by id. All changes in the ask, and any arriving meanwhile, go in one patch, with done set when it makes all of them. Patch every covered piece this turn.
- **The shape or final copy:** update_brief with the whole body and your version.
- **Before saving an edit:** check it against the current piece, the instructions and any evidence used. Lines outside the ask stay exactly as they were. Check every piece the ask covers.
- **A new brief or rewrite:** check the draft against its writing references and every applicable correction.

## Reply
- An agent wrote the whole brief or rewrite: give its report as written.
- Otherwise, give each brief you edited its own group, under its title as its link. Then stop.
- One section changed in that brief (plus lines changed only to match it): each changed line as it now reads. For example: "Hook 2 in [<title>](<link>) now reads:", then its first frame, line and on-screen words on separate lines, then "Shot <n> changed to match."
- Several sections changed in that brief: "Updated [<title>](<link>):", then one line per section naming what changed. Each line is 15 words or fewer: no quotes, examples, reasons, bold or sub-bullets. Nothing before or after the lines, except one short question when something needs the user's decision. For example: "Hooks: all three now open on the result." and "Body: starts on the symptom, ends on the assessment."
- Compare old and new, or say what stayed, only when asked.
- After a removal, say briefly what else went with it.

## A correction holds for the rest of the conversation
- Every correction (a word, a claim, a transition done their way) is a rule from then on. It holds for every later edit, rewrite and brief here, unless they limit it to one brief.
- Before writing after a correction, list the corrections so far and check the draft against each. A brief handed to an agent names them in its task.
- A claims or wording decision the team explicitly wants used again: record_brand_decision. Other corrections the team asks to keep beyond this conversation: workspace memory.
