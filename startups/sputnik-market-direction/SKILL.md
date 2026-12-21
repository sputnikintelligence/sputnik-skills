---
name: sputnik-market-direction
description: See where your market is going through podcasts and newsletters, using Sputnik. Finds what's changing, who is moving in, where the money goes and what people disagree on, then raises questions about your features and the value you offer. Use for "where is our market going", "what's changing in our space" or "should we rethink what we build". Not for what customers say about their work (sputnik-icp) or a close look at named competitors (sputnik-competitors).
---

# See where your market is going through podcasts and newsletters

Founders, investors and customers talk about where a market is heading on podcasts and in newsletters every week. This skill finds what they are saying now, compares it with what they said earlier, and asks what it could mean for your features and the value you offer.

It shows what's shifting and raises questions. The team decides what to do about it.

## 1. Agree on the market

Work out three things from the context you already have (earlier conversations, memory, project files), and from the company's website if there are gaps:

- **The market:** who buys, what they buy, and what they'd use instead. "AI bookkeeping for small businesses" works. "Fintech" is too wide.
- **What we offer today:** the main features, and the value customers pay for
- **What we're wondering about:** the two or three bets or doubts the team has right now

Show your best guess, short enough to read in half a minute, and say which parts you're unsure about. Then stop and wait for the answer.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

Use `search_posts`, with a few short searches for each question:

- **What's changing:** what buyers now expect, what's getting cheap or automated, what people have stopped doing
- **Who is moving in:** new startups, and big companies adding this to what they already sell
- **Where the money goes:** funding, acquisitions, prices, budgets, and companies that shut down
- **What people disagree on:** look for the skeptics too, not only the excited ones

Every word has to appear somewhere in the post, so two or three words work better than a sentence. OR, AND and brackets work. Exact phrases don't. Keep private company details out of the queries.

**Compare recent with earlier.** Something is only new if people weren't saying it before.

- Search the last three months (`window: 3months`), then run the same search over a `year` or `all`. The longer window includes the recent posts too, so check the dates and pick out the older ones.
- The best comparison is the same show or the same person, earlier and now. `list_posts` with a `source` or `person` gives you their posts by date.
- Don't use the number of results as proof of a trend. Sputnik's coverage changes over time, so more posts can just mean more shows were added.

## 3. Read before you quote

Search excerpts are pieces stitched together, so never quote from them. Open the handful of posts that matter most with `get_transcript` (podcasts) or `get_post` (newsletters), including a few of the earlier ones.

- Copy quotes exactly and check who is speaking. If you can't tell, say so.
- **Ask what the speaker sells.** A founder who says everyone will soon use AI agents, and sells AI agents, may be right, but say so next to the quote. The same goes for investors talking about their own companies, and for guests whose company sponsors the show.
- Skip ads. Count an episode once, even if it appears under several show names.

## 4. Share what you found

Three to five shifts. For each one, keep these apart:

- **What people said:** real quotes, each with who said it, what they sell if it matters, where, when, and a link
- **What's different from before:** the earlier evidence. If you found none, say you can't tell whether it's new.
- **What we make of it:** your reading, marked as yours, and who disagrees
- **A question for us:** about a feature, or the value we offer. For example, "If the basic version of this becomes free, what are customers paying us for?"

Then list what isn't changing, if people are clear about it. That is useful too.

Sputnik covers a selection of shows and newsletters, not all of them. If a question gets only a few voices, say so. Use the public link when there is one; a `sputnik_url` only opens for people with a Sputnik account.

Then keep talking. The user may want to test one shift further, or look for the best argument against it.
