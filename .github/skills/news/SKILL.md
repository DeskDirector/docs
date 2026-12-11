---
name: news
description: Write or publish short customer-facing news and announcements for DeskDirector PSA or Tokity. Use when preparing portal news, downtime notices, or security update notices.
---

# News notices

News appears in a floating portal panel, not as a long article. Write a short Markdown notice, normally a small title and one paragraph. Occasional emoji can improve readability. Typical topics include scheduled downtime and applied security patches.

Be clear and accurate; do not invent schedules, patch status, or security assurances. Ask for missing information needed to write a reliable notice.

## Publishing

Determine the target platform and news date. Ask if either is unclear. Use an ISO-date filename such as `2026-12-10.md`.

| Platform | News file | Configuration |
| --- | --- | --- |
| PSA | `docs/_contents/admin/home/news/YYYY-MM-DD.md` | `docs/_contents/admin/home/news.json` |
| Tokity | `Toki_Iti/tech/home/news/YYYY-MM-DD.md` | `Toki_Iti/tech/home/news.json` |

When publishing, write the Markdown file and update its platform's JSON configuration:

- `filePath`: the relative path to the news item, such as `news/2026-12-10.md`.
- `expiresAt`: the confirmed expiry as an ISO date-time, for example `2027-01-10T00:00:00Z`.

Confirm the expiry with the requester each time they ask for news. Normally suggest 30 days after the given news date, or one to two weeks after a scheduled event. Do not silently choose an expiry or assume a time zone when it is unclear.
