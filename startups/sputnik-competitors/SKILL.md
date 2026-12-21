---
name: sputnik-competitors
description: Hear what your competitors say about their strategy, customers and pricing on podcasts and in newsletters, and what customers, investors and commentators say about them, using Sputnik. Also shows where they advertise. Use for "what are our competitors saying", "what do people say about this competitor" or "where does this competitor advertise". Not for where the whole market is going (sputnik-market-direction) or choosing shows to sponsor yourself (sputnik-sponsorships).
---

# Hear what your competitors say, and what others say about them

Founders say things on podcasts that never make it to their website: who they're going after, what isn't working, how they think about price. This skill finds those moments, and what customers, investors and commentators say about them.

## 1. Agree on who the competitors are

Work out two things from the context you already have (earlier conversations, memory, project files), and from the company's website if there are gaps:

- **Competitors:** three to five at most, with the names of their founders. Include the way customers do it today if that's the real competition, such as a spreadsheet, a freelancer or doing nothing.
- **What we want to know:** for example how they price, which customers they want next, or why people leave them

Show your best guess, short enough to read in half a minute, and say which parts you're unsure about. Then stop and wait for the answer.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

**What they say themselves.** Find their people with `search_people`, by name or with the company in `bio`. Not everybody has a bio, so try the founders' names too. Then `list_posts` with that `person` gives every episode they were on, newest first. Compare an old interview with a new one to see how their story changed.

**What others say about them.** Use `search_posts` with the company name and one or two words, such as pricing, switched, cancelled, or a rival's name. Every word has to appear somewhere in the post. OR, AND and brackets work. Exact phrases don't.

- Many company names are ordinary words. "Ramp" is also something sales teams and factories do. Add the founder's name, the product category or a rival, and check that each result is about the company.
- A post can match because of an ad the host read out. That's not an opinion about the company.

**The way customers do it today.** Search for the job and the workaround, such as "receipts spreadsheet". People rarely call it a competitor.

**Where they advertise.** `search_sponsors` finds the brand, and `get_sponsor` shows which shows its ads ran on and when they were last heard. That tells you which audience they're paying to reach. These are ads that were heard, not deals that were signed, because platforms insert some of them.

Keep private company details out of the queries.

## 3. Read before you quote

Search excerpts are pieces stitched together, so never quote from them. Open the handful of posts that matter most with `get_transcript` (podcasts) or `get_post` (newsletters), and read around the quote. Some episodes have no transcript, only show notes. Don't quote those as if the guest said them.

- Copy quotes exactly and check who is speaking. If you can't tell, say so.
- Say how each speaker is connected: founder, customer, investor, rival or outsider. An investor praising a company they own part of is not a neutral voice.
- Check whether the company sponsors the show. A friendly interview or a warm mention from the host may be paid for.
- A founder's numbers are their own claim. Report them that way.
- The same episode can appear under several show names. Count it once.

## 4. Share what you found

For each competitor, keep it short:

- **What they say:** their strategy, customers and pricing, in their own words
- **What others say:** praise and complaints, and who it comes from
- **Where the two don't match**
- **Where they advertise,** if they do

Every quote needs who said it, where, when, and a link. Use the public link when there is one; a `sputnik_url` only opens for people with a Sputnik account. End with two or three questions the team could discuss.

Sputnik covers a selection of shows and newsletters, not all of them. Small companies may not appear at all, and real customers are harder to find than founders. If there's little or nothing on a competitor, say that. It doesn't mean nobody talks about them.

Then keep talking. The user may want to go deeper on one competitor or read a whole interview.
