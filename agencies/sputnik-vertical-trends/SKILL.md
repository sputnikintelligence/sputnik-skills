---
name: sputnik-vertical-trends
description: See what everyone in one vertical is talking about this quarter, using Sputnik. Finds the main topics in its podcasts and newsletters, what's new since the quarter before, and where people disagree, with quotes. Use for "what's happening in higher education", "trends in specialty retail" or "quarterly trends post for our agency". For where a startup's own market is going, use sputnik-market-direction.
---

# What everyone in a vertical is talking about

If your agency works in one vertical, clients expect you to know what's going on in it. Once a quarter, this skill looks at what its podcasts and newsletters talked about, what changed, and where people disagree. Use it in client conversations, or as the start of your own article.

It's a sample of what people said and wrote. It isn't a survey, and the result should never read like one.

## 1. Agree on the vertical

Work these out from the context you already have, and from the agency's website if there are gaps:

- **The vertical,** narrow enough to be useful. "Independent outdoor shops" gives better results than "retail".
- **Whose view matters:** the people who run these organizations, the ones who sell to them, or both
- **What it's for:** a client meeting, a newsletter, an article
- **The quarter:** the last three months, unless they want something else

Show your best guess, briefly, with the five or so topics you expect to find. Then stop and wait for the answer. The agency knows this vertical and will spot what's missing.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

1. **Find the voices.** Use `search_posts` with the vertical's own words and note which shows and newsletters are really about it. General news and politics shows will turn up too. If only a handful are about the vertical, say so before you go on.
2. **Find the topics.** Read what those sources published this quarter with `list_posts` and `source`, starting with the titles. Let the topics come from there, so you don't only find what you expected.
3. **Follow each topic** with `search_posts`, to see who else talks about it and who disagrees.
4. **Look at the quarter before.** `window` always counts back from today, so there is no setting for an earlier quarter. Search the past `year` with `sort` set to `recency`, page back with `cursor` until the dates are right, and check `published_at`.

Every word has to appear somewhere in the post, so use two or three words. OR, AND and brackets work. Exact phrases don't.

## 3. Read before you call it a trend

Open the posts that matter with `get_transcript` (podcasts) or `get_post` (newsletters). Search excerpts are pieces stitched together, so never quote from them.

- A topic needs at least three independent sources. One newsletter that writes about it every week is one voice. So are several newsletters from the same publisher.
- Don't use search totals to show growth. Sputnik keeps adding sources, so a bigger number can just mean a bigger index. Compare what the same sources talked about in both quarters.
- "New" means you looked at the quarter before and didn't find it, or found it discussed differently.
- Copy quotes exactly, check who is speaking, and say whether they work in the vertical or sell to it. Skip ads.

## 4. Share what you found

- **Three to five topics,** the most discussed first, each with what people are saying and one or two quotes: who, where, when, and a link
- **What's new** since the quarter before, and what went quiet
- **Where people disagree,** with both sides in their own words
- **What it could mean for clients:** a few questions to ask them, not predictions
- **How it was made,** in two sentences: which shows and newsletters, which dates, and that it's a selection and not a survey. Keep this in anything the agency publishes.

Say "several newsletters raised this", not "the industry thinks". Use the public link when there is one, because a `sputnik_url` only opens for people with a Sputnik account.

Then offer to turn it into an article or talking points. For an article, ask the agency for its own view first. That's the part readers can't get anywhere else.
