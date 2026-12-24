---
name: content-brief
description: "Use when the owner wants a new or improved page planned (and optionally drafted) so it answers a real customer question in Google and AI assistants."
version: 1.0.0
author: Pierce Hammonds / Leverage AI
license: MIT
metadata:
  hermes:
    tags: [seo, aeo, content, brief, page-draft, schema]
    category: leverage-seo-aeo
---

# Content brief

## When to use
- "Write me a page for [service] in [town]."
- A gap from the site audit or keyword research.
- "I want ChatGPT to mention us when people ask about [topic]."
- Refreshing an old page that is thin or out of date.

## What to ask for if missing
- The service, product or topic, and the town or area if local.
- Who the page is for and what they should do next (call, book, request a quote).
- Real facts: what is included, process, typical timeline, price range if the owner shares it, warranty, licenses.
- Customer questions about it (from the FAQ or Customer Support).
- Whether they want just the brief, or the brief plus a full draft.

## Steps
1. **Pick one main question.** The one thing the searcher wants answered. Write it in the customer's words.
2. **List related questions.** Three to eight follow-ups real customers ask. Mark the source (owner, FAQ, Search Console, what shows in search results).
3. **Check what exists.** Is there already a page on the site for this? Improve it instead of making a duplicate.
4. **Outline.** Direct answer first (two or three sentences an AI assistant could quote). Then sections for what is included, process, cost factors, why this business, service area, FAQ, call to action.
5. **List facts needed.** Anything not in the Second Brain becomes `[ask owner: ...]`.
6. **Plan links.** Which existing pages link to this one, and which it links to.
7. **Suggest schema.** Usually Service and FAQPage, plus LocalBusiness on the home or contact page. Fill only with real facts.
8. **Draft (if asked).** Owner's voice. Customer first. No stuffing the same phrase over and over. No claims you cannot back up.

## Output template

```
Content brief - [page title] - [date]
Page: [new / update of URL]   Goal: [call / book / quote]
Main question: [ ]
Suggested title tag: [ ]   Meta description: [ ]   H1: [ ]

Direct answer (top of page):
[2-3 sentences]

Outline
H2 [ ] - [what goes here]
...
FAQ: [questions]

Facts needed: [ask owner: ...]
Internal links: from [pages] / to [pages]
Schema: [type] - [JSON-LD block, real facts only]
Call to action: [ ]

[Full draft, if requested]
```

## Checks before handing over
- The direct answer actually answers the main question in plain words.
- Every claim is from the owner's facts or marked as a gap.
- No invented reviews, awards, years in business, prices or ratings.
- Schema matches what is visible on the page.
- Not a near-copy of another page on the site or a competitor's page.
- Nothing published. The owner or Developer posts it after approval.
