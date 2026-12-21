---
name: sputnik-customer-language
description: Find the words customers use for the problem you solve, in podcasts and newsletters, using Sputnik, so you can use them on your site, in your pitch and in your emails. Use for "how do customers describe this problem", "voice of customer research" or "our homepage sounds like jargon". Not for what customers care about overall (sputnik-icp) or how rivals are discussed (sputnik-competitors).
---

# Find the words your customers use

Most companies describe a problem in their own words, and customers use different ones. This skill finds how customers talk about the problem when nobody is selling to them, so you can use the same words on your site, in your pitch and in your emails.

## 1. Agree on the customer, the problem and your current words

Work out three things from the context you already have, and from the company's website:

- **Customer:** who has the problem. Their job and their kind of company.
- **Problem:** what goes wrong for them, in one plain sentence with no product in it
- **Current wording:** three to five phrases the company uses for it now, copied from the homepage, pitch or emails

Show your best guess and say what you're unsure about. Then stop and wait for the answer. If the customer is wrong, you'll collect the wrong people's words.

## 2. Search Sputnik

Sputnik is a searchable index of podcasts and newsletters, with transcripts. It needs its connector: https://sputnikintelligence.com/mcp. If it isn't connected, say so, point the user to https://sputnikintelligence.com to sign up if they don't have an account yet, and stop. Don't fill in from memory or web search.

Use `search_posts`, in two directions:

- **Customers describing the problem.** Search for the everyday things around it, not the name of the category. For returns software, try `returns refund Shopify (annoying OR nightmare OR hate)`, not "returns management". The words of annoyance matter: without them you mostly get vendors and how-to guides. Newsletters written by customers about their own week are especially good, and so are shows that interview them.
- **The company's own words.** Search each current phrase and look at who uses it. It may be mostly vendors and trade press.

Search tips:

- Every word has to appear somewhere in the post, so use two to four words. OR, AND and brackets work. Exact phrases don't: a search for a phrase also finds posts where the words are far apart.
- When you find a show or newsletter full of customers, search inside it with `source`.
- When you find a good phrase, search for it too, to see if other customers say it.
- Keep private company details out of the queries.

## 3. Read before you quote

Search excerpts are pieces stitched together, so never quote from them. Open the post with `get_transcript` (podcasts) or `get_post` (newsletters) and find the exact words.

- **Check that the speaker has the problem.** A founder of a tool, a consultant or an agency is describing someone else's problem. Leave their phrases out, even the good ones.
- Skip ads. Hosts read them in their own voice, and they are full of phrases that sound like customers: "duct-taped", "messy spreadsheets", "a nightmare".
- If the host says the phrase and the customer only agrees, it's the host's phrase.
- Transcripts have mistakes. If the wording looks odd, say it needs a listen before anyone uses it.
- The same episode or newsletter can appear twice. Count it once.

## 4. Share the words

- **Phrases customers use,** about five to ten. For each: the phrase, the real quote it comes from, who said it and what they do, where, when, a link, and which current wording it could replace.
- **Words customers don't use:** current phrases you searched for and didn't hear from any customer. Say who does use them. This means "not in what Sputnik covers", not "never".
- **Words to keep:** where the company already sounds like its customers

Say how many different people each phrase comes from. One person saying it once is a lead to test, not a pattern. If you found only a few customers talking about the problem, say so and give a short list. Don't fill it up with vendor phrases or your own.

Use the public link when there is one; a `sputnik_url` only opens for people with a Sputnik account. Quotes are for learning the words. To publish one with a person's name on it, like a testimonial, the company needs to ask that person first.

Then offer to rewrite one thing with these words, such as the homepage headline or the first line of an email.
