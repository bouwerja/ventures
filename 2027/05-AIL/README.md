# 05 — AIL Launched

## Overview
- **Goal:** Build and launch **AIL** — 100% hand-written (**NO LLM code**), reusing your mature Node.js + **MariaDB (`mysql2`)** + Svelte 5/`shadcn-svelte` + **Nginx** stack from ZaPoll and Contested-Games.
- **Priority:** **High**
- **Target Window:** **Aug 1 – late Oct 2027**
- **Time Budget:** **`260 hrs`** *(`245 hrs` build + `15 hrs` folded-in learn-on-the-go docs time)*

> [!IMPORTANT] Action Item Before Aug 1
> AIL doesn't have a spec note in your vault yet. Spend the first 2–3 hours freezing a crisp `SPEC.md` (core problem, v1 features, MariaDB schema, out-of-scope v2 list) so it fits cleanly inside `260 hrs`.

---

## Goals & MVP Checklist
- [ ] Write `SPEC.md` defining AIL's core v1 loop and explicit "Not in v1" list.
- [ ] Clone your ZaPoll/Contested-Games starter template (auth + MariaDB + Svelte 5).
- [ ] Implement core backend domain logic & MariaDB schema.
- [ ] Build clean, responsive Svelte 5 + `shadcn-svelte` UI.
- [ ] Manual QA, OWASP sanity check, and production deployment behind **Nginx**.
- [ ] Write a short README documenting architecture and setup.

---

## Phase Timeline (`260 hrs`)

| Dates | Hours | Focus |
| :--- | ---: | :--- |
| **Aug 1 – Aug 21** | `55 hrs` | Spec freeze, repo setup from starter, MariaDB schema & base API routes |
| **Aug 22 – Sep 18** | `80 hrs` | Core backend features & business logic |
| **Sep 19 – Oct 16** | `85 hrs` | Core Svelte 5 + `shadcn-svelte` UI views, forms & state management |
| **Oct 17 – Oct 31** | `40 hrs` | Bug fixes, polish, Nginx production deploy & launch |

---

## Learn-On-The-Go Resources (Free Official Docs)

| Topic | Free Official Docs | Use When... |
| :--- | :--- | :--- |
| **Node.js & Backend** | [Node.js Learn Guides](https://nodejs.org/en/learn) · [Express.js Docs](https://expressjs.com/) / [Fastify Docs](https://fastify.dev/) | Refactoring services, async queues, structured logging |
| **MySQL / MariaDB** | [MariaDB Docs](https://mariadb.com/kb/en/documentation/) · [`mysql2` Docs](https://sidorares.github.io/node-mysql2/docs) | Complex queries, migrations, indexes, backups (`mysqldump`) |
| **Frontend UI** | [Svelte 5 Docs](https://svelte.dev/docs/svelte/overview) · [SvelteKit Docs](https://svelte.dev/docs/kit) · [shadcn-svelte Docs](https://www.shadcn-svelte.com/) | Forms, tables, responsive polish, error states |
| **Security & Deploy** | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) · [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html) | Security review, `proxy_pass`, HTTPS & caching headers |

---

## Completion Gate
- [ ] AIL is live behind Nginx with HTTPS, usable end-to-end, and documented in a short README.
- [ ] 100% hand-coded (zero LLM code).
