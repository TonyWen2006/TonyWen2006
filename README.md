# Wen Tongxiang

**Financial Engineering × Artificial Intelligence**

I'm a Year 2 undergraduate at **The Hong Kong University of Science and Technology (HKUST)** studying Financial Engineering with an extended major in Artificial Intelligence. I focus on building structured, verifiable AI workflows, financial-data tools, and candid engineering feasibility analyses.

## Selected projects

| Project | What I built & outcome |
| --- | --- |
| **[Slipbook](https://github.com/TonyWen2006/slipbook)** | Local-first personal finance ledger PWA evolved from my earlier GOFA AI receipt-tracker internship work. Connects every transaction to its proof via PDF/photo receipt OCR, multi-currency accounting, statement reconciliation (CSV/XLSX/OFX/QIF/PDF), Monthly Close, and verified ZIP backup/recovery (`0.2.0-rc.1` Beta, 118 automated tests passed). |
| **[NovelForge](https://github.com/TonyWen2006/NovelForge)** | Deterministic long-form Chinese web novel creation engine (`v0.3.0`, pure Python 3.11 stdlib, MIT). Includes a local Web Studio (`nf serve`), SQLite FTS5 search, 0-token style/continuity linter, transactional unique-anchor patcher with rollback, state/foreshadowing ledger with conflict tickets, and a zero-API Gemini Web UI bridge. |
| **[dealora](https://github.com/Leonxu6/dealora)** *(Co-contributor)* | Open-source AI sales employee agent. Co-developed mail synchronization reliability — authored merged [PR #89](https://github.com/Leonxu6/dealora/pull/89) fixing interrupted-pass recovery in `MailSync._sent_by_owner` so unqueued owner-sent emails (`owner_mail:<id>`) are safely recovered without duplicating Dora's own messages, plus regression tests (`327 passed, 1 skipped`). |
| **[Wi-Fi Integrated RF Wireless Charging](https://github.com/TonyWen2006/wifi-rf-charging-feasibility)** *(Docs)* | Conceptual proposal, literature review (19 references), and candid limitations analysis — explicitly documenting why Friis path loss, ISM EIRP caps, RF-to-DC efficiency, and ICNIRP exposure limits restrict meter-range Wi-Fi power transfer to ultra-low-power trickle charging rather than fast charging. |
| **Library seat occupancy management** | Analyzed student survey data with Python to quantify peak-hour shortages and designed a real-time occupancy notification workflow comparing AI-based vs. rule-based trade-offs. |

## Core stack & focus

| Domain | Focus |
| --- | --- |
| **Quantitative & data** | `Python` `SQL` `C++` `Excel` · DCF valuation, probability, accounting reconciliation |
| **AI & agentic systems** | `Prompt engineering` `Multimodal OCR` `Agentic workflows` · deterministic state & verification |
| **Product & engineering** | `TypeScript` `Next.js` `React` `SQLite FTS5` `IndexedDB` `Supabase` `Git / GitHub` `Vitest / pytest` `Vercel` |

Currently iterating on **Slipbook** (reliability & mobile UX) and **NovelForge** (long-horizon consistency & style governance), while exploring quantitative finance, financial-data infrastructure, and grounded AI applications.
