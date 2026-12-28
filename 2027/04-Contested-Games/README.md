# 04 — Contested-Games Launched

## Overview
- **Goal:** Build and launch **Contested-Games** (`contested-games.net`) — 100% hand-written (**NO LLM code**), reusing your Node.js + **MariaDB (`mysql2`)** + Svelte 5/`shadcn-svelte` + **Nginx** stack from [ZaPoll](../03-ZaPoll/README.md).
- **Priority:** **High**
- **Target Window:** **Apr 1 – late Jul 2027**
- **Time Budget:** **`330 hrs`** *(`305 hrs` build + `25 hrs` folded-in learn-on-the-go docs time)*
- **Existing Vault Notes:** [Contested-Games Spec Folder](../../Contested-Games%20%28contested-games.net%29/New%20Contested%20Games%20Spec.md)

---

## Goals & v1 MVP Scope
- [ ] Freeze strict v1 MVP scope (log future features in a `v2 Backlog` note).
- [ ] User registration, login, profile & connected gaming account IDs.
- [ ] Integration with **1–2 game APIs** first (don't try to support every platform in v1).
- [ ] Competition / bracket groups matched by baseline rank/habits + goal tracking.
- [ ] Transparent skill/metric leaderboard calculation & final placement logic.
- [ ] **South African Legal & POPIA Compliance Basics:**
  - **Zero-Chance Rule:** No random draws or luck-based prizes (strictly top metric/skill placements).
  - **Wording Directive:** Use *Registration Fee*, *Administration/Hosting Fee*, *Prize Pool*, and *Leaderboard Placements* — never gambling/betting terms.
  - **POPIA:** Secure/encrypted sensitive fields, explicit consent, no third-party data sharing.
- [ ] Deployed live behind **Nginx** with HTTPS, backups, and error logging.

---

## Phase Timeline (`330 hrs`)

| Dates | Hours | Focus |
| :--- | ---: | :--- |
| **Apr 1 – Apr 25** | `70 hrs` | MVP spec freeze, reuse ZaPoll starter, MariaDB schema, user accounts, POPIA consent flow |
| **Apr 26 – May 23** | `85 hrs` | External game API client, scheduled data polling/sync, rate-limit & retry handling |
| **May 24 – Jun 27** | `95 hrs` | Competition/group engine, scoring & ranking calculations, leaderboard UI (`shadcn-svelte`) |
| **Jun 28 – Jul 18** | `55 hrs` | Admin/entry fee flow (or sandbox/waitlist if gateway approval pending), OWASP hardening |
| **Jul 19 – Jul 31** | `25 hrs` | End-to-end QA, Nginx deploy, smoke test & launch |

---

## Learn-On-The-Go Resources (Free Official Docs)

| Topic | Free Official Docs | Use When... |
| :--- | :--- | :--- |
| **External APIs & Fetching** | [MDN Fetch API Guide](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · [MDN HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) | Calling game APIs, handling `429` rate limits, timeouts & retries |
| **MySQL / MariaDB** | [MariaDB Docs](https://mariadb.com/kb/en/documentation/) · [`mysql2` Docs](https://sidorares.github.io/node-mysql2/docs) | Indexing leaderboards, transactions, `?` parameterized queries |
| **Security & Hardening** | [OWASP Top 10](https://owasp.org/www-project-top-ten/) · [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Protecting user accounts, sessions, inputs & payment callbacks |
| **SA Legal / Privacy** | [POPIA Official Info (popia.co.za)](https://popia.co.za/) | Consent checkboxes, data minimization, encryption & privacy notice |
| **Frontend UI** | [Svelte 5 Docs](https://svelte.dev/docs/svelte/overview) · [SvelteKit Docs](https://svelte.dev/docs/kit) · [shadcn-svelte Docs](https://www.shadcn-svelte.com/) | Leaderboard tables, competition cards, progress tabs & dialogs |
| **Reverse Proxy & Deploy** | [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html) | Configuring `proxy_pass`, HTTPS, rate limiting & logs |

---

## Completion Gate
- [ ] Live on a public URL behind Nginx with HTTPS.
- [ ] Real users can register, link at least 1 supported account/data source, join a competition, and view skill-based leaderboards.
- [ ] Zero gambling terminology & zero chance-based payouts.
- [ ] 100% hand-coded (zero LLM code).
