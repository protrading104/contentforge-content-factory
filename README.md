# 📣 ContentForge — AI Content Repurposing Factory

One article in → a week of social content out. An **n8n + Gemini** pipeline that turns a long-form article into a LinkedIn post, a 3-tweet X thread and a Telegram post — each written for its channel's format — then files them as **drafts in a review queue** and previews every draft in Telegram. Publish only what you approve.

> 💼 **Available for hire** — [my Fiverr profile](https://www.fiverr.com/protrading104)

## How it works

```
Source article (markdown / URL)
   └─► Gemini: channel-aware rewrite → strict JSON
         { linkedin_post, twitter_thread[3], telegram_post, hashtags[5] }
   └─► Content Queue sheet: one Draft row per channel
   └─► Telegram: preview of each draft for approval
```

- Every channel gets its own format: LinkedIn hook + CTA question, numbered 1/3-3/3 tweets under 260 chars, friendly Telegram post with emojis.
- Drafts land with `Status: Draft` — a human approves before anything is published (auto-posting is a one-node add-on per channel).
- Swap the source node to RSS, Google Docs or a form to feed it your real content.

## Repo contents

| Path | What it is |
|---|---|
| `workflows/contentforge-setup.json` | Run once — creates the Content Queue spreadsheet |
| `workflows/contentforge-factory.json` | The repurposing pipeline |
| `sample-data/source-article.md` | Demo article used by the pipeline |

## Quick start

1. Import both JSONs, attach **Google Sheets**, **Telegram**, **Google Gemini** credentials.
2. Run **Setup**, pick the created spreadsheet in "Save to content queue", set your chat id.
3. Hit **Run repurposing** — three channel drafts appear in the queue and in your Telegram.

## Stack

n8n · Google Gemini · Google Sheets · Telegram Bot API

---
*Want your blog turned into a content machine? → [Hire me on Fiverr](https://www.fiverr.com/protrading104)*
