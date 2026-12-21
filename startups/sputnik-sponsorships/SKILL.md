---
name: sputnik-sponsorships
description: Find podcasts and newsletters worth sponsoring, using Sputnik. Finds the ones your customers follow, who sponsors them now and where similar companies advertise, then makes a short list to contact. Use for "which podcasts should we sponsor", "find newsletters to advertise in" or "where do our competitors advertise". Not for getting on a show as a guest (sputnik-podcast-guest) or what is said about competitors (sputnik-competitors).
---

# Find podcasts and newsletters to sponsor

A small show that your customers love can be a better place for your money than a big one they've never heard of. This skill finds shows and newsletters that fit, checks who sponsors them now, and gives you a short list to contact.

## 1. Agree on who you want to reach

Work out these from the context you already have, and from the company's website:

- **Customer:** who should hear the ad. Their job and their kind of company.
- **Similar companies:** three to five that sell to the same people. Competitors, and also companies that sell them something else.
- **Goal and limits:** what the ad should do (signups, demos, getting known), rough budget, country, podcasts or newsletters or both

Show your best guess and say what you're unsure about. Then stop and wait for the answer.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

Find candidates in two ways:

- **By topic.** Use `search_posts` with things these customers deal with at work, and note which shows and newsletters keep coming up. `search_sources` only finds names, so it can't do this. `list_collections` shows ready-made groups by subject; if one fits, search inside it with `collection`.
- **By sponsor.** Look up each similar company with `search_sponsors`, then `get_sponsor` for the shows it was heard on. Check `last_seen_at`: some of those ads ran years ago.

A show that comes up both ways is a strong candidate.

## 3. Check each candidate

Open each one with `get_source`, look at its latest posts with `list_posts`, and read one or two of them with `get_transcript` or `get_post`.

- **Is it for your customers?** Look at the guests and the topics, not just the description. A show about your customers isn't always for them.
- **Is it still going?** Check the date of the last post.
- **Who sponsors it now?** Open recent posts to see. A sponsor that keeps coming back suggests the ads may be working for them. Some are the host's own company, so don't count those.
- **What do the ads sound like?** Who reads them, how long they are, how many there are.
- **How big is the audience?** Often there's no number. Then write "unknown". If the show gives its own number, say it's the show's claim.

These are ads that were heard, not deals that were signed. Podcast platforms insert some of them, so a big brand on a small show may have no relationship with it. No sponsors listed means Sputnik didn't find any, not that the show takes none.

Never make up or estimate a price or an audience size. Sputnik doesn't have ad prices. The publisher does.

## 4. Share a short list

About five, best first. For each:

- **Why it fits** your customers, in a sentence or two
- **Evidence:** a recent post or two that show it, with links
- **Who sponsors it now,** and which similar companies were heard there and when
- **Audience:** the number and where it comes from, or "unknown"
- **What to ask the publisher:** price, downloads per episode after 30 days or newsletter opens and clicks, who the audience is, who reads the ad, whether you can start with a small test, and anything you couldn't find out

Then say which one or two you'd contact first and why. Mention any you looked at and dropped, if the team might expect to see them.

Sputnik covers a selection of shows and newsletters, so there may be good ones it doesn't have. If you found only two that fit, list two. Use the public link when there is one; a `sputnik_url` only opens for people with a Sputnik account.

Offer to draft a short email to the publisher. The user sends it themselves.
