# Project DIVA Web

Flagship full-stack web application built around the **Hatsune Miku: Project DIVA** universe — designed in three deliberate layers: **Product**, **Systems**, and **AI**.

---

## Architecture by Layers

1. **Product Layer (Active — Frontend SPA):**
   Interactive bilingual (**English / Vietnamese**) showcase covering Vocaloid characters, 27 spotlight modules (skins), iconic PVs, version timeline, filterable series history, producers, and live concerts. Highlights include 3D `FlipCard` profiles with live **Diva Room Accent Sync** (`--page-accent`), **PV Director Mode**, **Technical Zone HUD**, **Magical Mirai Penlight Canvas FX**, and a native HTML5 `<dialog>` Settings drawer.
2. **Systems Layer (Next — Java Spring Boot 3 Backend):**
   Clean layered REST backend (`Controller -> Service -> Client/Repository`) hosting `POST /api/chat` as a secure server-side proxy with DTO validation, global exception handling (`@ControllerAdvice`), CORS allowlisting, and rate limiting — with PostgreSQL & community features planned post-MVP.
3. **AI Layer (Next — Gemini Tool-Calling Agent):**
   Hybrid 3-tier Vocaloid/DIVA assistant on `/chat` grounded in read-only catalog getters (`frontend/src/data/public.js`) to prevent hallucination on catalog facts while answering general Vocaloid questions within explicit boundaries.

---

## Tech Stack

| Layer | Stack |
|---|---|
| **Frontend (active)** | React 19, Vite 8, React Router 7, `react-i18next` (`en`/`vi`), pure CSS (no Tailwind) |
| **Backend (P1 next)** | Java 17/21, Spring Boot 3.x, Gemini API Proxy (PostgreSQL + Spring Security in P3) |
| **Tooling** | ESLint 10 flat config, npm *(Vitest baseline added in P0)* |

```text
project-diva-web/
├── frontend/              # React 19 + Vite SPA (active)
├── backend/               # Spring Boot 3 plan & .env.example (scaffold in P1)
├── master_roadmap.md      # Single source of truth for upcoming phases (P0–P3)
├── CURRENT_PROG.md        # Living current-state progress log
└── AGENTS.md              # Engineering & workflow conventions
```

---

## Local Setup & Run

### Prerequisites
- **Node.js** 20+ and **npm**

### Install & develop

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

### Scripts

```bash
cd frontend
npm run lint      # ESLint 10 flat config
npm run build     # Production build → frontend/dist
npm run preview   # Preview production build
```

### Notes
- Static media currently lives under `frontend/public/` for offline/local demo (migration to CDN/object storage is scheduled before production deploy).
- Never commit secrets: `.env` / `.env.local` are gitignored; see `backend/.env.example` for backend variables.
- Local AI/CLI workspace directories (`.grok/`, `.claude/`, `terminals/`, `agent-tools/`, `mcps/`) stay on disk and are ignored by Git.

---

## Roadmap & Status

- **Upcoming phases (`P0` Hardening → `P1` Spring Boot + Gemini `/chat` → `P2` CDN/Design System → `P3` Community):** see **[`master_roadmap.md`](./master_roadmap.md)** (single source of truth).
- **Current completed state & known items:** see **[`CURRENT_PROG.md`](./CURRENT_PROG.md)**.
- **Backend architecture & API plan:** see **[`backend/README.md`](./backend/README.md)**.

---

## License & Credits

Unofficial fan project. **Project DIVA**, Hatsune Miku, and related trademarks belong to **SEGA** and **Crypton Future Media**. Built for educational and engineering portfolio purposes.
