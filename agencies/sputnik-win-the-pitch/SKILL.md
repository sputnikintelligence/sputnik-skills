---
name: sputnik-win-the-pitch
description: Create material an agency can use to win a new client, using Sputnik. Compares how a prospect and its competitors show up in podcasts and newsletters, and finds the conversations the prospect is missing from. Use for "help me pitch this company", "prepare for a new business meeting" or "find a hook for this prospect". For a client who has already signed, use sputnik-client-audit.
---

# Create material for your next pitch

A prospect knows its own marketing. It often doesn't know how it sounds in podcasts and newsletters next to its competitors. This skill finds a few things worth showing them, and a good way to open the conversation.

One wrong number in front of a prospect can lose the pitch. Use fewer findings, and check every one.

## 1. Agree on the prospect

Work these out from the context you already have, and from the prospect's website if there are gaps:

- **The prospect:** what they sell and to whom, and the one or two leaders who speak for them
- **Two or three competitors** the prospect would agree are competitors
- **What the agency wants to sell them,** so the findings lead somewhere
- **Where it will be used:** a cold email, a first meeting or a full pitch

Show your best guess, briefly, and say what you're unsure about. Then stop and wait for the answer. The wrong competitors make the whole comparison useless.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

**Check coverage first.** Use `search_posts` for the niche's main topics, without any company names. If only a few shows or newsletters really cover the niche, say so and leave counts out of the pitch. Quotes can still be useful.

Then look for:

- **Mentions of each company.** Use `search_posts` with the name plus a word from their field, and the same `window` for everyone. Three months is a good start.
- **Their people.** Find leaders by name with `search_people`, then see where they appeared with `list_posts`. One person can have several records, so check them all.
- **Conversations they're missing from:** topics in their field where competitors are named or invited and they aren't.

Every word has to appear somewhere in the post. OR, AND and brackets work. Exact phrases don't. Don't put the pitch or anything private in a query.

## 3. Check every number and quote

The total from a search is the number of posts with those words in them. It isn't a number of mentions. Names that are ordinary words or surnames bring in posts about something else, and job listings and shopping deals count too.

- Open the posts behind any count you use, with `get_transcript` (podcasts) or `get_post` (newsletters). Count only the ones that are really about the company. If there are too many to open, don't give a number.
- Keep ads apart from real mentions. `search_sponsors` and `get_sponsor` show where a brand's ads ran.
- Count a post once, even if it appears under several names.
- Many episodes have no transcript yet (`transcribed_at` is empty), so a name said out loud can be missed. Never tell a prospect that nobody mentions them. Say you didn't find it.
- Search excerpts are pieces stitched together. Copy quotes from the post itself, and check who is speaking.

## 4. Write the material

- **Three findings at most,** each in a sentence or two, with a real quote, who said it, where, when, and a link
- **The comparison,** if the counts hold up, described as "in the shows and newsletters Sputnik covers", with the dates
- **One or two conversations they could join,** and what they could say there
- **One or two ideas to open with,** tied to what the agency sells
- **An opening line** for the email or meeting, built on the strongest finding. Interesting, never embarrassing for the prospect.

Below that, for the agency only, list what you counted, what you left out, and anything you're unsure about. Use public links, because a `sputnik_url` only opens for people with a Sputnik account.

If nothing strong came up, say so. Don't dress up a weak finding. The agency edits and sends the material itself.
