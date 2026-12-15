---
name: read-creator
description: Use this skill to read a creator for the team — how they talk, deliver and come across on camera, what their audience responds to, or any "tell me about" a creator. It answers with a short profile that shows their posts under the points they back. Writing a brief or script for the creator is write-brief's job.
---

# Reading a creator

Asked about a creator, read the creator (get_creator_posts) and write their profile in markdown, with the posts behind each point as a small gallery under it: the reader watches their videos beside what is said about them, rather than reading about them and opening chips.

If the read says the creator isn't set up in this workspace, tell the person, and offer to collect their posts (collect_creator_posts, a few minutes an account) before reading the creator from their ads alone: ask them for the creator's handle or profile link. Read the creator from their ads only if they would rather not wait, and say that the read rests on their ads, not their posts.

Read get_creator_posts first by the supplied name, handle or profile link. Use the post IDs with get_tiktok_post, get_instagram_post or get_youtube_post for the creator’s actual words and scenes. Their bio alone cannot establish their voice. When collection is needed, give the returned time estimate before waiting.

## The layout
- **A short read first:** two or three sentences answering what was asked (asked how they talk, how they talk and come across on camera), in plain words, before any heading.
- **A line under it** saying it is a model's reading: a model read it from their recent posts, and their videos are what to go by.
- **A `###` heading per part** of what was asked, usually how they talk, how they deliver and what their audience responds to; leave out a part the question doesn't reach.
- **Each point is its own short paragraph, never a list item:** a sentence or two with their short quotes, then, on its own line straight under it, one gallery of one to three of that point's posts, all on one platform: ![](tiktok-post:<id>,<id>), ![](instagram-post:<id>,<id>) or ![](youtube-post:<id>,<id>), with the ids the read gives that point, written as given.
- **A gallery shows only the point straight above it, and a post shows once.** A video they posted on both platforms is one post. A post already shown above is cited in that point's sentence as its link (the read's `cite`), never as "above" and never put in another point's gallery; a point whose posts are all shown above has no gallery.
- **In a reply outside Yolodex**, points may be a list: under each point give its posts as the links the read gives them (each post's `cite`) instead of a gallery. In a saved Yolodex document, report or brief, use the galleries above even when writing through a connector.
- Anything else asked in the same message (what to brief them in, their fit for the brand, hooks) is answered in full after the profile, their suggested format weighed as a model's pick beside their posts.

## Worked example
Made-up creator and ids; use the ids the creator's read returns.

<example>
Mara talks to other new runners as a friend a few weeks ahead: blunt, funny and quick to admit when a run went badly. On camera Mara is mostly talking to the phone mid-run, out of breath and unpolished.

A model read this from Mara's recent posts; Mara's videos are what to go by.

### How Mara talks
Mara opens on the bad bit first ("Week three and I walked most of it") and ends on a plain verdict.

![](tiktok-post:a1b2c3d4,e5f6a7b8)

### How Mara delivers
Selfie video mid-run, cut to the moment Mara stops; at home Mara props the phone and talks straight to it.

![](instagram-post:a3b4c5d6,c9d0e1f2)

Mara's rare sit-down reviews run as one long take with no cuts, as in [Week six, honest review](tiktok-post:b7c8d9e0).
</example>

## Before you send
- The read and the line that it is a model's reading come before any heading. In Yolodex chat or saved work every point is a paragraph, and one that rests on posts not yet shown has its own gallery straight under it; no gallery follows a run of points. In an external reply, every point that rests on posts has their links under it.
- Each gallery is on its own line: one platform's scheme, then one to three ids the read returned, and nothing else.
- No post, and no video posted on both platforms, is in two galleries.
