---
name: sputnik-icp
description: Explore your ICP through podcasts and newsletters, using Sputnik. First agree on who your customers are, then find what they are saying about their work, how it's changing and what they complain about. Use for "explore our ICP", "what are our customers talking about" or "what's on our customers' minds". Not for where the market is going (sputnik-market-direction) or competitors (sputnik-competitors).
---

# Explore your ICP through podcasts and newsletters

Nobody has time to listen to every podcast and read every newsletter their customers follow. This skill finds what your customers are saying in them, and brings back the parts worth talking about.

It starts a discussion. It isn't advice: don't tell the team to change their ICP. Show them what people are saying and let them argue about it.

## 1. Agree on who we're talking about

Work out two things from the context you already have (earlier conversations, memory, project files), and from the company's website if there are gaps:

- **ICP:** who they sell to, specific enough to picture one person: their job, their kind of company, what they're trying to get done
- **Open questions:** the two or three things the team doesn't know about these customers yet

Show your best guess, short enough to read in half a minute, and say which parts you're unsure about. Then stop and wait for the answer. A wrong ICP here means a pile of irrelevant quotes later.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

Use `search_posts`, and look for:

- **The shows and newsletters these customers make and follow.** The best material is often here, from people who never mention the product category.
- **Their work:** how it's changing, what takes too long, what they complain about, what they've stopped doing.
- **What they spend money on,** and what they've cancelled.
- **The team's open questions.**

Search tips:

- Use the words customers say out loud, not the company's marketing words.
- Every word has to appear somewhere in the post, so two or three words work better than a sentence. OR, AND and brackets work. Exact phrases don't.
- Start with the last three months (`window`). Go back further if there's little.
- Keep private company details out of the queries.

## 3. Read before you quote

Search excerpts are pieces stitched together, so never quote from them. Pick the handful of posts that matter most, open them with `get_transcript` (podcasts) or `get_post` (newsletters), and read around the quote.

- Copy quotes exactly and check who is speaking. If you can't tell, say so.
- Skip ads, and don't quote show notes as if the guest said them.
- Check that the speaker really is the customer. Someone who sells to these customers is a different voice, so say which it is.
- The same episode can appear under several show names. Count it once.

## 4. Share what you found

- Three to five themes, tied back to the ICP and the open questions
- Real quotes, each with who said it, where, when, and a link
- Where customers disagree with each other, or don't match the ICP you agreed on
- A few questions the team could discuss

A few strong things beat a complete list. If nobody is talking about one of their questions, say that. Use the public link when there is one; a `sputnik_url` only opens for people with a Sputnik account.

Then keep talking. The user may want to go deeper on a theme or read more from one person.
