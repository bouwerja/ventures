# 03 — ZaPoll Launched

## Overview
- **Goal:** Build and publicly launch **ZaPoll** — 100% hand-written (**NO LLM code**), **learning the core stack on the go** as you build it. It also produces your reusable starter architecture (auth + MariaDB + Svelte 5/`shadcn-svelte` + Nginx) for Contested-Games and AIL.
- **Priority:** **High**
- **Target Window:** **Jan – late Mar 2027** *(running alongside [Pi NAS](../02-Raspberry-Pi-NAS/README.md) in January)*
- **Time Budget:** **`230 hrs`** *(`165 hrs` build + `65 hrs` folded-in learn-on-the-go docs time)*
- **Stack:** Node.js (`Express` or `Fastify`) · **MySQL / MariaDB (`mysql2`)** · Svelte 5 + SvelteKit + Tailwind + `shadcn-svelte` · **Nginx**

---

## Goals & MVP Definition
- [ ] Freeze ZaPoll's v1 user flow and MariaDB schema in `SPEC.md`.
- [ ] User auth (register, login, logout, hashed passwords, HttpOnly cookie sessions).
- [ ] Core ZaPoll CRUD & polling/voting flows backed by MariaDB (`?` parameterized queries).
- [ ] Responsive UI built with Svelte 5 Runes + `shadcn-svelte`.
- [ ] Deployed on a live public URL behind **Nginx** reverse proxy with HTTPS, `.env` secrets, and error logging.
- [ ] Keep repo structure clean (`routes/` → `controllers/` → `services/`) so it doubles as your starter template for Contested-Games.

---

## Phase Timeline (`230 hrs`)

| Dates | Hours | Focus |
| :--- | ---: | :--- |
| **Jan 1 – Jan 31** | `60 hrs` | Spec freeze, Node.js/Express or Fastify setup, MariaDB schema & first CRUD routes *(learning JS backend + SQL on the go)* |
| **Feb 1 – Feb 28** | `75 hrs` | Auth (bcrypt/argon2 + HttpOnly cookies) + Svelte 5 / SvelteKit / `shadcn-svelte` UI *(learning frontend on the go)* |
| **Mar 1 – Mar 21** | `65 hrs` | Core polling logic, validation, mobile responsiveness, edge cases & manual QA |
| **Mar 22 – Mar 31** | `30 hrs` | **Nginx** reverse proxy deploy, HTTPS, graceful shutdown, smoke test & public launch |

---

## Learn-On-The-Go Resources (Free Official Docs)

Open only the doc you need for the feature you're coding right now:

| Topic | Free Official Docs | Use When... |
| :--- | :--- | :--- |
| **Node.js & Async JS** | [Node.js Learn Guides](https://nodejs.org/en/learn) · [Node.js `http` Docs](https://nodejs.org/api/http.html) | Wiring ES modules, `fs/promises`, `async/await`, env vars |
| **Backend Framework** | [Express.js Guide](https://expressjs.com/en/starter/installing.html) *or* [Fastify Guide](https://fastify.dev/docs/latest/Guides/Getting-Started/) | Setting up routing, middleware, validation, error handling |
| **MySQL / MariaDB** | [MariaDB Docs](https://mariadb.com/kb/en/documentation/) · [`mysql2` Docs](https://sidorares.github.io/node-mysql2/docs) | Designing tables, `JOIN`s, connection pooling, `?` placeholders |
| **Auth & Security** | [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OWASP Session Mgmt](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) | Building register/login/logout, HttpOnly cookies, CORS headers |
| **Svelte 5 Runes** | [Svelte Interactive Tutorial](https://svelte.dev/tutorial) · [Svelte 5 Docs](https://svelte.dev/docs/svelte/overview) | Writing `$state`, `$derived`, `$effect`, `$props` components |
| **SvelteKit** | [SvelteKit Docs](https://svelte.dev/docs/kit) · [SvelteKit Hooks](https://svelte.dev/docs/kit/hooks) | File-based routes, load functions, form actions, auth guards |
| **Styling & UI** | [Tailwind Core Concepts](https://tailwindcss.com/docs/styling-with-utility-classes) · [shadcn-svelte Docs](https://www.shadcn-svelte.com/) | Responsive layout, `Button`, `Card`, `Dialog`, `Tabs`, `Table` |
| **Reverse Proxy & Deploy** | [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html) · [Express Prod Best Practices](https://expressjs.com/en/advanced/best-practice-performance.html) | Configuring `proxy_pass`, HTTPS, logs & `systemd` |

---

## Pitfalls to Watch
- Mixing CommonJS `require` with ES module `import`.
- Reading old Svelte 4 tutorials (`export let`, `$:`) instead of Svelte 5 Runes.
- String-concatenating SQL instead of `?` parameterized queries in `mysql2`.

## Completion Gate
- [ ] Live on a public URL behind Nginx with HTTPS.
- [ ] Auth, MariaDB persistence, and core ZaPoll flow work end-to-end.
- [ ] 100% hand-coded (zero LLM code).
