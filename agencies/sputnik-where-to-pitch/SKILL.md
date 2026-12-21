---
name: sputnik-where-to-pitch
description: Find five podcasts or newsletters to pitch for one client this month, using Sputnik, with the reason, a recent episode or issue to refer to, the angle and a short draft pitch for each. Use for "where should we pitch our client", "find podcasts for our client" or "this month's pitch list". For a founder looking for podcasts to go on themselves, use sputnik-podcast-guest.
---

# Five places to pitch your client this month

Hosts and writers ignore pitches from people who clearly don't know their show. This skill finds five shows or newsletters that fit your client right now, and gives you something real to say to each. You can run it again every month.

## 1. Agree on the client and the story

Work these out from the context you already have, including earlier pitch lists, and from the client's website if there are gaps:

- **The client:** what they do, and who they want to reach
- **The person to pitch,** and what they can talk about that others can't
- **What's new this month:** a launch, some data, an opinion
- **Already pitched:** which shows and newsletters, and what came back

Show your best guess, briefly. Always ask what was pitched before, even if you think you know. Then stop and wait for the answer. Pitching the same host twice by accident makes the agency look careless.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

- Start with `search_posts` on the topics the person can talk about, over the last three months (`window`). Note which shows and newsletters keep coming up. `search_sources` only searches names, so it won't find shows by topic.
- Run it once for podcasts and once for newsletters (`source_type`). They bring up different things.
- Look up competitors and people like the client's with `search_people` and `list_posts`. A show that had one of them on may want another view.
- Every word has to appear somewhere in the post, so use two or three words. OR, AND and brackets work. Exact phrases don't.
- Keep unannounced client news out of the queries.

## 3. Check each one before it makes the list

Look at the last five to ten posts with `list_posts` and `source`, and drop it if:

- it has stopped publishing
- it's a podcast that never has guests, or a newsletter that never quotes or features anyone
- the client was on it recently, or it was already pitched
- the topic came up once by chance, and the audience is somebody else

Then open one recent episode or issue with `get_transcript` or `get_post` and read enough to say something true about it. If there's no transcript, choose another episode, or refer only to what the show notes say.

`get_source` has audience numbers for some shows. If there are none, say so and don't estimate. A small show with the right listeners is often the better pitch.

## 4. Share the five

For each one:

- **The show or newsletter,** who runs it, and a link
- **Why it fits:** who it reaches and why this month
- **What to refer to:** a recent episode or issue, with the date and link
- **The angle:** one topic for this audience, not the client's general story
- **A draft pitch** of under 120 words: what you noticed in that episode or issue, what the client's person can add, and one easy question to end on. Plain words, no flattery, and no claim that the agency is a regular listener.

Put the best one first. If only three are good, give three. Don't fill the list.

Don't send anything. The agency edits the pitches, finds the right contact and sends them. Finish with a short list of the names and the date, so the agency can keep it and paste it in next month.
