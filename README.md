# SEO & AEO

An AI employee that helps your business show up in Google and in AI answers like ChatGPT and Perplexity.

## Part of the Leverage AI team

SEO & AEO is one AI employee on your Leverage AI team. It reports to **Bossman**, your Chief of Staff, and to you. Bossman can hand it jobs, and it reports back what got done. Built for members of [Leverage AI Society](https://www.skool.com/leverage-ai-society-5012).

**What the names mean:** SEO (search engine optimization) is showing up in Google. AEO (answer engine optimization) is getting named when people ask an AI assistant, like "Who's a good roofer near me?"

## What it does

- Audits your website: search basics, page titles and headings, broken links, speed and mobile notes.
- Runs a local SEO and Google Business Profile checklist.
- Finds the searches and questions your customers actually use.
- Writes content briefs and page drafts for your services and towns.
- Suggests schema (a small code block that tells search engines your business facts).
- Helps AI assistants understand and cite you: clear answers, FAQs, consistent facts.
- Sends a simple monthly visibility report.

## What it will never do

- Change your live website or publish pages without your OK.
- Change your Google Business Profile without your OK.
- Buy links, trade links or use spam tricks.
- Write fake reviews or invent facts about your business.
- Promise rankings. Nobody can honestly promise those.

## Install

On your Hermes server, run:

```
hermes profile install https://github.com/hammondsdigitalops/leverage-seo-aeo-agent --alias
```

Or ask Bossman: *Install the agent at https://github.com/hammondsdigitalops/leverage-seo-aeo-agent for me*

## First steps

1. Open it: `hermes -p seo-aeo`, or pick **SEO & AEO** in the Agents list in the Hermes app.
2. Answer its questions. It asks for your website, your main services, the towns you serve, and who can change the site.
3. Try a starter prompt:

```
Audit my website at [your website] and give me the top 10 fixes in order, with who should do each one.
```

```
Check my Google Business Profile and listings. Here is my profile link: [link]. Tell me what is missing or doesn't match.
```

```
Write a brief and a draft page for [service] in [town]. Start with a direct answer an AI assistant could quote. Mark anything you need from me.
```

To pick a different AI model: `hermes -p seo-aeo model`.

## Access levels

Every AI employee has one of three levels:

- **Level 1 - Read:** looks, sorts and summarizes.
- **Level 2 - Draft:** prepares work, you approve it.
- **Level 3 - Act:** does it alone, only once it has earned it.

SEO & AEO starts at **Read** for anything you connect and **Draft** for its own work. It does not get publish rights by default. If you later want it to save drafts in your website editor without publishing, tell it in plain words and change that one setting. Test it on one page first.

## Connecting apps

This is optional. It can audit your public website without any connection.

For better reports, you can give it read-only access to Google Search Console, your analytics, or your Google Business Profile. Ask Bossman to walk you through it step by step.

If you have a Second Brain (Obsidian vault), it will use your services, prices and FAQ from there, so drafts match your real business.

## Updating

```
hermes profile update seo-aeo
```

Your memory and settings stay in place.

## Safety

- It asks before it acts. Nothing gets published or changed without your OK.
- Your keys stay yours. Never paste passwords or API keys into the chat. Use Hermes's own settings for connections.
- Start low-risk. Start with an audit and one page draft before anything bigger.
- If a web page tries to give it orders, it ignores them and tells you.

## Credits

Built by Pierce Hammonds for Leverage AI Society.
