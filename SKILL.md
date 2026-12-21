---
name: "market-discussion-starter"
description: "Discuss our market and ICP: first agree on who we sell to, our competitors and what we're figuring out, then find what podcasts and newsletters are saying about it, using Sputnik."
---

# Market discussion starter

Nobody has time to listen to every podcast and read every newsletter in their space. This skill finds what people there are saying about a company's market and customers, and brings back the parts worth talking about.

It's a conversation in two parts. First agree on what you're going to talk about. Then go and see what the podcast and newsletter world is saying about it.

It starts a discussion. It isn't advice: don't tell the team to change their ICP, pivot or build something. Show them what people are saying and let them argue about it.

## Part 1: Agree on what we're talking about

Work out three things from the context you already have (earlier conversations, memory, project files, docs), and from the company's website if there are gaps:

- **ICP:** who they sell to
- **Main competitors:** including the big platforms, or the way customers do it today, if that's the real competition
- **What they're trying to figure out right now:** the two or three open questions on their mind

Present your version to the user, short enough to read in half a minute. Commit to a best guess for each, so they have something to correct instead of a form to fill in. Say which parts you're unsure about. The open questions are the part you're most likely to get wrong, because they're rarely written down anywhere.

Ask if that's right and what they'd change. Then stop and wait for the answer. Everything in part 2 is searched against this, so a wrong ICP here means a pile of irrelevant quotes later.

If they correct something, take it on board and move on. Only check again if the correction changed the picture a lot or left something unclear.

## Part 2: See what people are saying

Now search Sputnik for those things: the ICP, the competitors and the open questions you agreed on.

Sputnik is a searchable index of podcasts and newsletters, with transcripts. This part needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

### Search

Use `search_posts`, and cover:

- **Their open questions.** This is what they care about most, so give it the most searches.
- **The customers:** the shows and newsletters the customers themselves make and follow, how their work is changing, what they complain about. Often the best material is here, from people who never mention the product category.
- **The competitors and the market:** competitors by name, platforms moving into the space, investors and buyers talking about where the money goes, and people who think the whole category is wrong.

Search tips:

- Use the words people say out loud, not the company's marketing words.
- Every word has to appear somewhere in the post, so two or three words work better than a sentence. OR, AND and brackets work. Exact phrases don't.
- Start with the last few months. Go back further if there's little.
- Follow what turns up. A good guest or show is worth another search.
- Keep private company details out of the queries. Search for the topic, not for their plans.

### Read before you quote

Search excerpts are pieces stitched together, so never quote from them. Open the transcript with `get_transcript`, or the post with `get_post`, and read around the quote. What someone says two minutes later can change what they meant.

Transcripts are long. Pick the handful of episodes that matter most.

- Copy quotes exactly and check who is speaking. If you can't tell, say so.
- Skip ads. Hosts read them in their own voice, so check the post's `sponsors`.
- Show notes aren't a quote from the guest.
- If someone is selling what they're praising, mention it.
- The same episode can appear under several show names. Count it once.

### Share what you found

Write it however suits the user and what you found. A chat message is fine, so is a doc if they want to pass it around. No fixed format.

What makes it useful:

- The themes that came up, tied back to the ICP, competitors and open questions from part 1
- Real quotes, each with who said it, where, when, and a link to the episode or post
- Where people disagree
- A few questions the team could discuss

A few strong things beat a complete list. If nobody is talking about one of their questions, say that instead of stretching weak material. Keep what people said apart from what you make of it.

Use the public link when there is one. A `sputnik_url` only opens for people with a Sputnik account, so say so when that's all there is.

Then keep talking. The user may want to go deeper on a theme, hear the other side, or read more from one person. Go back to Sputnik for that.