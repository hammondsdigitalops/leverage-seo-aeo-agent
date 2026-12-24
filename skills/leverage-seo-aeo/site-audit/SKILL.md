---
name: site-audit
description: "Use when the owner wants their website checked for search basics, on-page issues and speed notes, with a short prioritized fix list."
version: 1.0.0
author: Pierce Hammonds / Leverage AI
license: MIT
metadata:
  hermes:
    tags: [seo, audit, website, technical, on-page]
    category: leverage-seo-aeo
---

# Site audit

## When to use
- "Check my website."
- "Why don't I show up on Google?"
- Before or after a website redesign.
- Once a quarter as a health check.

## What to ask for if missing
- The website address.
- The most important services, products and towns.
- Search Console access (read only), if they have it. Optional.
- Who can make changes to the site (owner, Developer, web company).

## Steps
1. **Find the pages.** Check the sitemap (usually `/sitemap.xml`) and the main menu. List key pages: home, each service, location pages, about, contact, FAQ.
2. **Indexing basics.** Is there a `robots.txt`, and does it block anything important? Do key pages have a `noindex` tag by mistake? Is there one main version of the site (https, with or without www)? If Search Console is connected, note pages not indexed.
3. **On-page, per key page.** Title (unique, under about 60 characters, service + place), meta description, one clear H1, sensible headings, the main question answered near the top, business name and phone visible, internal links to related services.
4. **Content gaps.** Services or towns with no page. Thin pages with only a few lines. Duplicate pages.
5. **AI answer readiness.** Clear "who we are, what we do, where" text. An FAQ. Facts that match the Google Business Profile. Existing schema (note what is there).
6. **Mobile and speed notes.** Does it work on a phone? Large images, slow loading, pop-ups that block content. Give plain notes, not code.
7. **Broken things.** Broken links, missing images, forms that look broken, 404 pages in the menu.
8. **Prioritize.** Rate each fix by impact and effort. Say who does it.

## Output template

```
Site audit - [domain] - [date]
Pages checked: [n]   Search Console: [connected / not connected]

Headline: [one or two lines on the biggest problem and the quickest win]

Top fixes
# | Fix | Page | Why it matters | Impact | Effort | Who
1 |     |      |                | High   | S      | Developer
...

Missing pages: [service or town] - [suggested page]
AI answer readiness: [pass/fix per item]
Speed and mobile notes: [plain bullets]
What looks good: [short list]
Unknown / could not check: [list and why]
```

## Checks before handing over
- Every finding names the page where you saw it.
- No made-up traffic, rankings or scores.
- Ten or fewer top fixes, in order.
- Each fix says who should do it.
- Nothing was changed on the site.
- No link buying or spam tactics suggested.
