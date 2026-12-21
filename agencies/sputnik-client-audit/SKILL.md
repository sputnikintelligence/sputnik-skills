---
name: sputnik-client-audit
description: Audit a new client's voice in podcasts and newsletters, using Sputnik. Finds where the client's leaders have spoken or been cited, what they keep saying, how they come across next to competitors, and the gaps. Use for "audit our new client", "where has their CEO spoken" or "how does this client come across". To win a client who hasn't signed yet, use sputnik-win-the-pitch.
---

# Audit a new client's voice in podcasts and newsletters

At the start of an engagement you need to know what the client has already said in public, and what others say about them. This skill collects it, so your first working session starts from real quotes instead of the client's own version.

## 1. Agree on who to look at

Work these out from the context you already have, and from the client's website if there are gaps:

- **The client's voices:** two to four leaders who speak for the company, with their titles
- **One or two competitors,** and who speaks for them
- **What the client wants to be known for,** in one sentence

Show your best guess, briefly, and say what you're unsure about. Then stop and wait for the answer. The agency may know that a leader has left, or that a founder doesn't do interviews.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

There are two different things to find:

- **Where they spoke or wrote.** Find each person by name with `search_people`, then list what they were on with `list_posts` and `person`.
- **Where others mentioned or cited them.** Use `search_posts` with the person's name plus the company, then the company plus a word from its field. A person's own list doesn't include mentions.

Search tips:

- The same person can have several records, and different people share a name. Not everybody has a bio, so check the show and the episode before you decide who it is.
- `search_posts` looks at the past year by default. Use `all` for the full history. Interviews are rare, and one from two years ago still counts.
- Every word has to appear somewhere in the post. OR, AND and brackets work. Exact phrases don't.
- Do the same searches for the competitors, or the comparison isn't fair.
- Keep what the client told you in private out of the queries.

## 3. Read what they said

Open the main appearances with `get_transcript` (podcasts) or `get_post` (newsletters), and read them properly. Search excerpts are pieces stitched together, so never quote from them.

- Copy quotes exactly and check who is speaking. Some transcripts only say "Speaker 2". Work it out from the introduction, or say you can't tell.
- If an episode has no transcript, list it as an appearance, but don't guess what was said. Show notes are the show's words.
- Keep three things apart: what the leader said, what others said about them, and ads.
- "How they come across" needs evidence. Point to the answer that was vague or the story that worked, with the quote.

## 4. Share the audit

- **Where they've been:** each appearance with the show, date and link, then the mentions that matter
- **What they keep saying:** two to four messages that come back, with quotes, and whether they match what the client wants to be known for
- **How they come across** next to the competitors: clearer, vaguer, more technical, more quoted
- **The gaps:** topics competitors talk about and the client doesn't, claims without a story behind them, leaders nobody has heard from
- **Two or three questions** for the first working session with the client

Sputnik covers a selection of shows and newsletters, so say this isn't a full press history, and ask the client which appearances are missing. If there's very little, say so plainly. A client that hardly shows up is a finding too, as long as the field itself is well covered.

Use the public link when there is one. A `sputnik_url` only opens for people with a Sputnik account.
