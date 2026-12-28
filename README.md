# Ventures — 2027 Master Plan

> [!NOTE] Operating Rules
>
> - **Code policy:** 100% hand-written (**NO LLM code**).
> - **Stack:** JavaScript/Node.js (`Express` or `Fastify`) · **MySQL / MariaDB (`mysql2`)** · Svelte 5 + SvelteKit + Tailwind + `shadcn-svelte` · **Nginx** · Python (Crypto bot / scripts) · MicroPython (Pico & ESP).
> - **Learning format:** **Learn-on-the-go** — free official docs embedded inside each project's `README.md` (no standalone upfront learning project).
> - **Baseline:** Level `1` across the web stack; Level `0` on microcontrollers; Crypto bot infra ~90% done.
> - **Protected Time:** **Thu & Fri evenings (`16:30–22:00`)** completely off + **`7.5 hrs/day` on Sat & Sun** (`08:00–11:45` AM + `18:45–22:30` PM) with your girlfriend.

---

## 1. Time Capacity Summary

- **Work Schedule:** Mon–Fri, `06:00–15:00` (home at `~16:00`).
- **Gross Weekly Capacity:** **`30.5 hrs/week`** (`16.5 hrs` Mon–Wed + `7.0 hrs` Sat + `7.0 hrs` Sun).
- **10% Buffer:** `-3.0 hrs/week` (`156 hrs/year`).
- **Net Weekly Budget:** **`27.5 hrs/week`** (`1,430 hrs/year`).
  - **Coding & Hardware:** **`20.0 hrs/week`** (`1,040 hrs/year`)
  - **Steam Games:** **`7.5 hrs/week`** (`390 hrs/year` → **`33 games`** at `~11.8 hrs/game` mixed pace)

---

## 2. Active 2027 Project Matrix

| Project                                       | Folder                                                                           | Priority | Est. Hours | Execution Mode               | Target Window (2027)  |
| :-------------------------------------------- | :------------------------------------------------------------------------------- | :------- | ---------: | :--------------------------- | :-------------------- |
| **33 Steam Games Finished**                   | [2027/01-Steam-50-Games](./2027/01-Steam-50-Games/README.md)                     | **High** |  `390 hrs` | Concurrent (`7.5 hrs/wk`)    | Jan 1 – Dec 31        |
| **Raspberry Pi 3B+ NAS + Tailscale**          | [2027/02-Raspberry-Pi-NAS](./2027/02-Raspberry-Pi-NAS/README.md)                 | Medium   |   `25 hrs` | Early parallel               | Jan                   |
| **ZaPoll Launched** _(+ core stack docs)_     | [2027/03-ZaPoll](./2027/03-ZaPoll/README.md)                                     | **High** |  `230 hrs` | Sequential (first app)       | Jan – late Mar        |
| **Contested-Games Launched**                  | [2027/04-Contested-Games](./2027/04-Contested-Games/README.md)                   | **High** |  `330 hrs` | Sequential (after ZaPoll)    | Apr – late Jul        |
| **AIL Launched**                              | [2027/05-AIL](./2027/05-AIL/README.md)                                           | **High** |  `260 hrs` | Sequential (after CG)        | Aug – late Oct        |
| **Crypto Trading Bot** (reviews + new strats) | [2027/06-Crypto-Trading-Bot](./2027/06-Crypto-Trading-Bot/README.md)             | Medium   |   `69 hrs` | Quarterly (`~17.25 hrs/qtr`) | Mar / Jun / Sep / Dec |
| **Microcontroller Projects** (Pico & ESP)     | [2027/07-Microcontroller-Projects](./2027/07-Microcontroller-Projects/README.md) | Medium   |   `53 hrs` | Intermittent (`~4.4 hrs/mo`) | Jan – Dec             |
| **Extra Cushion / Polish / Debugging**        | —                                                                                | Buffer   |   `73 hrs` | Absorbs delays               | Scattered + Nov–Dec   |

**Totals:** `967 hrs` planned coding/hardware (`73 hrs` extra cushion inside `1,040 hrs`) + `390 hrs` Steam = **`1,357 hrs` planned / `1,430 hrs` net capacity** _(on top of `156 hrs/yr` 10% weekly buffer)_.

### Deferred to 2028 Backlog

- Basic Apache Airflow Clone (`150 hrs`)
- BI Services Website / `synapsestack.com` (`160 hrs`)
- 2 Obsidian Plugins (`100 hrs` — dropped, `+5 hrs` redistributed to each of the 7 active coding items above)

---

## 3. 2027 Year-at-a-Glance

```mermaid
flowchart LR
  P1["Jan: Pi NAS (25h)<br/>+ ZaPoll Kickoff"]
  P2["Jan – Mar: ZaPoll<br/>(230h, learn-on-the-go)"]
  P3["Apr – Jul: Contested-Games<br/>(330h)"]
  P4["Aug – Oct: AIL<br/>(260h)"]
  P5["Nov – Dec: Cushion & Polish<br/>(73h slack)"]
  P1 --> P2 --> P3 --> P4 --> P5
```

| Period        | Primary Coding Focus (`20 hrs/wk`)                                             | Ongoing / Recurring                              | Steam Target (`7.5 hrs/wk`) |
| :------------ | :----------------------------------------------------------------------------- | :----------------------------------------------- | :-------------------------- |
| **Jan – Mar** | **Pi NAS** (`25 hrs` ✅) + **ZaPoll** (`230 hrs` ✅, learning stack on the go) | Q1 Crypto (`~17 hrs`) + Pico/ESP (`~4.4 hrs/mo`) | ~8 games (`8 / 33`)         |
| **Apr – Jul** | **Contested-Games** (`330 hrs` ✅)                                             | Q2 Crypto (`~17 hrs`) + Pico/ESP (`~4.4 hrs/mo`) | ~11 games (`19 / 33`)       |
| **Aug – Oct** | **AIL** (`260 hrs` ✅)                                                         | Q3 Crypto (`~17 hrs`) + Pico/ESP (`~4.4 hrs/mo`) | ~8 games (`27 / 33`)        |
| **Nov – Dec** | **Extra Cushion / Polish / Debugging** (`73 hrs`)                              | Q4 Crypto (`~17 hrs`) + Pico/ESP (`~4.4 hrs/mo`) | ~6 games (**`33 / 33` ✅**) |

---

## 4. Sample Weekly Schedule (`27.5 hrs` net + `3.0 hrs` buffer)

| Day           | Block         |         Hours | Activity                                |
| :------------ | :------------ | ------------: | :-------------------------------------- |
| **Monday**    | `16:30–20:30` |     `4.0 hrs` | Deep Coding / Learn-on-the-go           |
|               | `20:30–22:00` |     `1.5 hrs` | Steam Gaming                            |
| **Tuesday**   | `16:30–20:30` |     `4.0 hrs` | Deep Coding / Learn-on-the-go           |
|               | `20:30–22:00` |     `1.5 hrs` | Steam Gaming                            |
| **Wednesday** | `16:30–20:30` |     `4.0 hrs` | Deep Coding / Learn-on-the-go           |
|               | `20:30–22:00` |     `1.5 hrs` | Steam Gaming                            |
| **Thursday**  | `16:30–22:00` | **Protected** | **Girlfriend / Social / Off**           |
| **Friday**    | `16:30–22:00` | **Protected** | **Girlfriend / Social / Off**           |
| **Saturday**  | `08:00–11:45` | **Protected** | **Girlfriend (Morning, `3.75 hrs`)**    |
|               | `11:45–15:45` |     `4.0 hrs` | Deep Coding / Crypto / Microcontrollers |
|               | `15:45–17:15` |     `1.5 hrs` | Buffer / Break                          |
|               | `17:15–18:45` |     `1.5 hrs` | Steam Gaming                            |
|               | `18:45–22:30` | **Protected** | **Girlfriend (Evening, `3.75 hrs`)**    |
| **Sunday**    | `08:00–11:45` | **Protected** | **Girlfriend (Morning, `3.75 hrs`)**    |
|               | `11:45–15:45` |     `4.0 hrs` | Coding / Weekly Review                  |
|               | `15:45–17:15` |     `1.5 hrs` | Buffer / Break                          |
|               | `17:15–18:45` |     `1.5 hrs` | Steam Gaming                            |
|               | `18:45–22:30` | **Protected** | **Girlfriend (Evening, `3.75 hrs`)**    |

**Totals:** `20.0 hrs` Coding + `7.5 hrs` Steam = **`27.5 hrs` Net** + **`3.0 hrs` Buffer (`10%`)**.

---

## 5. Vault Directory Map

- **[2027/README.md](./2027/README.md)** — Active 2027 timeline outline & links to every project README (`01`–`07`)
- **`BI Service (synapsestack.com)/`** — Existing BI Service blueprint _(deferred to 2028)_
- **`Contested-Games (contested-games.net)/`** — Existing Contested-Games spec & legal/business notes
- **`Draft (Go Apache Airflow)/`** — Earlier Airflow clone notes _(deferred to 2028)_
- **`GOFIC/`** · **`Marketing/`** · **`Overwatch/`** — Supporting venture & research notes

---

## 6. Key Risks to Watch

1. **Mon–Wed sleep window:** Coding until `20:30` + Steam until `22:00` leaves `~6.5 hrs` sleep before a `05:00` wake-up. Lean on your `3.0 hrs/wk` buffer on tired nights.
2. **Scope creep:** Freeze v1 `SPEC.md` before writing code for ZaPoll, Contested-Games, and AIL. Put extra ideas in a `v2 Backlog` note.
3. **No-LLM debugging:** Writing 100% by hand builds real mastery — keep your ZaPoll starter (`Node + MariaDB + Svelte 5 + Nginx`) clean so Contested-Games and AIL move much faster.
4. **Pi 3B+ hardware limits:** Connect via Ethernet (not 2.4GHz Wi-Fi) and never expose Samba port `445` publicly — use Tailscale/WireGuard.
