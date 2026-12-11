---
name: write-brief-from-trend
description: Use this skill to make a brief from a TikTok trend, a trend shown on the dashboard or one found in tiktok_trends, such as "create a brief from the TikTok trend …" or "make our version of this format or moment". It carries the process for choosing what the brand makes of the trend. Writing the brief itself is write-brief's job, or the workspace's own brief skill and template.
---

# A brief from a TikTok trend: take the trend, choose the brand's own way to make it

A trend gives a format or a moment. The brief tells the creator what to show inside the trend. The trend's example posts are one brand-less sample of the trend, so the setting they happen to show is no reason to use it. Choose the application from what this brand and its competitors have already shown works.

The steps below are a guide to judgement. Do the reads together in one step, then write and save promptly: the brief must not wait on research it does not use.

## 1. Read the trend and watch its examples
- `tiktok_trends` for the card (`what_to_make`, `why`, `also_under`, creators, dates) and `tiktok_trend_examples` for its posts: caption, views, creator, and `video_url`. Read every row: captions, creators and views are cheap and show the pattern.
- Watch the examples before writing: three to five with a `video_url`, spread across creators (all of them when there are fewer), in one video question batch rather than one by one, since watching is the slowest step. Pass `video_url` to ask_video_question or look_at_video_section, and never fetch_social_post a post that has one. The trend's sound, on-screen text, timing and shots come from what you watch.
- An example with no `video_url` is a photo post or one whose video could not be fetched. Do not fetch_social_post it: the fetch takes minutes and reads the same TikTok page that had no video for it. A page link is not a video file (ask_video_question refuses it), and search_tiktok returns other posts, not the trend's examples. When none of a trend's examples has a `video_url`, write from the card, captions, creators, views and dates, and say in the reply that no video was watched and why.
- When the examples are few or thin, widen: search_tiktok for the sound, tags and wording, and the workspace's `tiktok_posts`.

## 2. Work out the mechanics
From the examples say what is fixed and what is free: the sound, the caption or on-screen text pattern, the beat or reveal timing, the shot structure, against the subject, setting, cast, product and tone that vary from post to post. Only the free parts are the brand's to fill. A mechanic no watched example showed stays unknown; do not infer it from captions or the sound's name.
Also work out who is making and watching the trend (the creators and captions show it) and brief for that audience where the brand can reach it, rather than defaulting to its usual persona.

## 3. Look at the brand, then at everyone else's ads
- Own ads and what worked: find_top_performers and search_ads_manager for the settings, formats, creators, personas and angles that beat their neighbours.
- Competitors and the wider library: `competitor_ads('<topic>')` and `ad_library_ads('<topic>')` through run_sql, for ads already using this trend (its sound, its caption pattern, its format) and how they used it, and for what the category shows. Search for the trend itself first; no match is an answer too, so say it.
- The brand's own context where it matters: brand guidelines, the persona the team named, its recent briefs.

## 4. Choose the application
Pick where the trend's free parts meet something this brand or its competitors have proven: a setting, a persona or a creator type that worked, a competitor's use of the same trend worth doing differently. In the reply, give the team a line on why you chose it, linking the ad that shows it. Do not default to what the example posts show. When two applications are about equally good, choose one and tell the team in the reply what the other would change.

## 5. Write it short
- Use the workspace's own trend template or brief skill when it has one: its headings and rules outrank this skill's. Otherwise follow write-brief.
- Short enough to read in a minute. Every linked reference (an example post, an own or competitor ad) sits next to the thing it illustrates, and says what to look at in it.
- Say what must be cleared: a trending sound needs a licence for an ad, so give the brand's own or licensed alternative when there is none, matched to the beat only when you heard it. Say that trends age: name the newest example's date and how long the trend is likely to stay worth making.
- Use only figures the evidence states. Say an example was watched only when you watched it this turn; cite one you read but did not watch as read (caption, creator, views).
- Describe as seen or heard only what you watched this turn, in the brief and in the reply. The sound, music, colour, light, pacing, beat or reveal timing and shots of an example you did not watch are unknown: do not state them, compare the brief's video to them, or promise a match such as "the same beat drops" or "like the trend". Where the brief needs one of these and nothing watched shows it, give it as the brand's own direction, not as the trend's.
