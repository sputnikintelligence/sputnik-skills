---
name: sputnik-podcast-guest
description: Find podcasts where your founder would be a good guest, with a specific angle and a short draft pitch for each, using Sputnik. Use for "which podcasts should I go on", "get me on podcasts" or "write a podcast pitch". Not for paid ads (sputnik-sponsorships). For agencies doing this for a client, use sputnik-where-to-pitch.
---

# Find podcasts to be a guest on, and what to say

Hosts get a lot of pitches from people who have never listened to the show. This skill finds shows that have guests like you, reads what the host has been talking about, and works out what you could add.

## 1. Agree on the guest and what they know

Work out these from the context you already have, and from the company's website:

- **Guest:** who they are, what they've done, and which shows they've already been on
- **Audience:** who they want to reach
- **What they can talk about:** two or three things they know from doing the work. Numbers they can share, a mistake, something they believe that others in the field don't.

Show your best guess and say what you're unsure about. Then stop and wait for the answer. The third one matters most, and usually only the guest can answer it. Don't invent stories or numbers for them.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

Find candidates in two ways:

- **By topic.** Use `search_posts` with `source_type` set to podcast and the guest's subjects. Use two or three words: every word has to appear somewhere in the episode. Note which shows keep coming up.
- **By similar guests.** Think of people like this one: same stage, same field. Look them up with `search_people` (by name, or by words in their bio), then `get_person` to see the shows where their role is guest. Check the dates, because some will be years old.

## 3. Check the show, then read an episode

For each candidate, look at the last ten or so episodes with `list_posts`, and drop it if:

- It has no guests, or only famous ones when this guest isn't
- Its guests are a different kind of person. Some shows only have customers on, and never the people who sell to them.
- It has stopped, or this guest was on recently

For the ones left, read at least one recent episode close to the guest's subject with `get_transcript`. Don't propose an angle for a show you haven't read. Look for:

- What the host asks about, and what they keep coming back to
- What has already been covered. Search inside the show with `source` to check.
- A question that was left open, or a claim the guest has real experience with

The angle should add to that. "My founder story" isn't an angle. "Your guest said X, we tried it and this is what happened" is, if it's true.

Skip the ads, and check who said what before you mention it. Speaker names are sometimes missing or wrong.

## 4. Share about five shows

For each:

- **Why this show:** who it's for, and one or two recent guests like this one
- **The episode you read:** title, date, link, and what was said that the angle builds on
- **The angle:** one or two sentences, specific to this show
- **Audience size,** if `get_source` has it. Otherwise "unknown".
- **Draft pitch:** under 120 words, in the guest's own voice. Mention the episode, say what they'd add, and who they are in a sentence. No flattery. Put [brackets] where the guest needs to fill in a fact.

The pitch shouldn't claim the guest listened to the episode unless they did. Suggest they listen before they send it.

Sputnik covers a selection of podcasts, so there may be good ones it doesn't have. Three shows that fit beat five that don't. Use the public link when there is one; a `sputnik_url` only opens for people with a Sputnik account.

The user sends the pitches. Tell them to check the show's website for how it takes guests, and whether it charges them, because some shows do. Then ask which one they want to work on first.
