# App Factory — studio rules

One small web app a day, shipped in English for a worldwide audience.
CEO: Kei. Commander: BOSS Balalaika (Claude Code). Dashboard (Japanese): https://claude.ai/artifact/9SbFeznMhhGAwTbRLh3Dzb

## What we ship
- Small, single-purpose **static web apps** (HTML/CSS/JS, no build step, no server). Each one solves one concrete problem for one kind of person.
- Language: English. Japanese versions only for apps that already have traction.
- Hosting: GitHub Pages from this repo (`main`, root). Every app lives at `apps/<NNN>-<slug>/index.html`.
- Register every app in `apps.json` (the home page reads it).

## Per-app roles (every app gets this team)
| Role | Unit |
|---|---|
| Owner / idea & pricing line | Suzune (kikaku) |
| Demand & competitors | Rem & Ram (research) |
| Build | Motoko (content) |
| UI, icon, screenshots | Rei (design) |
| QA, privacy, terms, rights, [PR] labels | Shino (audit) |
| Pricing, checkout, affiliate links | Nino (eigyo) |
| Launch posts (Xwoman accounts, JP) + English launch copy | Marin (sns) |
| Numbers (visits, users, revenue, affiliate) | Mash (bunseki) |
| Grow / fix / kill decision | BOSS |

## Daily loop
1. Morning: read numbers, decide grow / fix / kill, pick today's app (who, what problem, why now).
2. Build: keep it shippable in a few hours. Use `assets/base.css` tokens. Works on phone width. Light + dark.
3. QA (Shino): works offline-ish, no console errors, no personal data leaves the browser unless stated, no other brands' logos/characters, privacy note present.
4. Ship: add to `apps.json`, commit to `main`, push.
5. Launch: Marin writes the JP build-in-public post and an English one-liner + description for launch sites.
6. Weekly: rank all apps by numbers; put next week's time on the winners.

## Monetization
- Prefer people paying (one-time "Pro" unlock or subscription) over ads.
- Affiliate links are allowed where a product recommendation genuinely fits the app. Always label them ("Contains affiliate links / [PR]"), follow each program's rules. Note: the existing Amazon tag is for amazon.co.jp only; English apps need their own program sign-up before any links are added.
- Never claim guaranteed income, never fake reviews or user counts.

## Constraints
- Kei's Claude plan has limits and there is no extra budget: keep each app small, reuse the shared CSS and patterns, no paid services without Kei's approval.
- Push straight to `main` (no PRs) unless Kei says otherwise.
- Money, pricing changes, new paid services, deleting apps: ask Kei first.
