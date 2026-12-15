# Spoken voice — how this person talks, not how an ad reads

Use this when writing new spoken copy or when an edit needs a different voice or delivery. A wording or length edit that keeps the voice works from the current line and the surrounding script.

## Where the voice comes from
- **The creator's own posts first.** How they talk to their followers, unpaid, is their voice: their openers and sign-offs, fillers and asides, how they name their audience, sentence length, slang, humour, regional spelling and contractions, what they never say. The most-viewed posts show what lands with their audience. A model's profile of their posts says where to listen; the posts win where the two differ. get_creator_posts names their posts without their words: before writing, open six to eight of its `mostWords` together with the posts its profile's points on how they talk and deliver name, in one call (get_tiktok_post, get_instagram_post, get_youtube_post).
- **Their past ads for the brand second.** Once a creator has made an ad, its words are partly the brief's and the brand's. Read them for how the creator delivers on camera, and lean on them only where their own posts are few.
- **With no creator,** the voice comes from what this brand's reference ads and its own customers actually say. Choose the reference creatives that performed (they beat the ads beside them, then did it again), read their transcripts and hooks beside customers' own words from reviews('<topic>') through run_sql; for the category's register, competitors' hooks and the speech observations in a competitor ad's details (get_competitor_ad_details, where you have it) carry the same signal. Keep the vocabulary, cadence, fillers and concrete nouns that make a source sound like a person talking, with each speaker's experience kept as theirs. A reference's language may inspire new copy without proving the new execution. When the brand has no transcripts or reviews yet, don't invent a voice or a quote; say so only if it affects the work.
- Take how they talk, never what they said: source language is material to transform, not a script to paraphrase, and no sentence of theirs is reused, whole or reworded, unless the person names it as material to follow. Take a reference's register, not its devices.
- "Make it sound less AI" is a request to go back and read the source language. Start with the examples in hand. Open more when they do not establish how the person speaks.

## Write it to be said
- Contractions, short sentences, half-sentences, the aside, the self-correction ("well, not everything, but…"). One idea per line, each line running into the next ("so", "and", "but honestly", "anyway").
- Words people use about their own lives. Copy that reads like a product page ("formulated", "transform your routine", "game-changer", "journey") is rewritten in the words the person would use to a friend.
- No line that only sets up the next ("So what changed?"), no reframe ("the real question isn't X, it's Y", "it's not X, it's Y"), no "honest answer?" reveal, no reflective summary or aphorism to close ("and that's what it's really about"), no stacked rhetorical questions, no tidy list of three benefits. These read as written by AI even when a reference uses them, unless the person names it as material to follow.
- **The read-aloud test:** say each line aloud as the creator. A line nobody would say to a friend on camera, a line that could sit on the packaging, or one that reads like a copywriter's shot list is rewritten in the source's register, not polished. A question in the hook gets a specific answer from this person's life, not a stance anyone could take.
- Fit the length to how they speak and the format's pace: about two and a half to three words a second spoken.

Example (made-up brand: Lark, a magnesium drink for sleep):
- Written: "Lark's magnesium blend has transformed my evening routine and helped me achieve deeper, more restful sleep."
- Said: "I have it about half nine, after the kids are down. And I'm not saying I'm sleeping like a baby, but I'm not staring at the ceiling at one either."
