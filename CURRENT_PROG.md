# Project DIVA Web — Progress

> Living **current-state log**. For upcoming phases (`P0`–`P3`), see [`master_roadmap.md`](./master_roadmap.md).

## Completed Features

- **Core Frontend SPA:** React 19 + Vite 8 + React Router 7 + `react-i18next` (`en`/`vi`, 260/260 key parity) + ESLint 10 flat config.
- **Signature Features:**
  - **Diva Room Accent Sync:** `useDivaAccent` + `--page-accent` persisted via `diva-accent`.
  - **DIVA History Scroller:** `useScrollReveal` + `.version-timeline--reveal` on `VersionAndGameplay`.
  - **PV Director Mode:** `usePvDirector` + `PvDirectorControls` (`wide` / `close` / `dynamic`).
  - **Technical Zone HUD:** `useTechnicalZone` + `TechZoneBar` on `VersionAndGameplay` & `SkinAndSong`.
  - **Magical Mirai Penlight Sync:** `useCanvasParticles` (`ambient` on `Home`, `burst` + `penlightColor` on `Concerts`).
- **Audit Batches 1–3 (L1–L12, M1–M5, M8) & Refactor Phases 1–4:**
  - Phase 1: `utils/storage.js` (`readStorage`/`writeStorage`), lean `AppContext.jsx`, shared `FlipCard.jsx` (`Characters` & `SkinSpotlight`).
  - Phase 2: Removed `data/content.js` monolith → domain modules (`characters`, `skins`, `gallery`, `songs`, `versions`, `producers`, `concerts`, `gameHistory`) + `*_BY_ID` / `GAMES_BY_PLATFORM` / `GAMES_BY_SERIES` O(1) indexes.
  - Phase 3: Unified storage on `utils/storage.js`; CSS modularized under `styles/*` + `index.css` cascade barrel.
  - Phase 4 (`M6` & `M7`): Deep i18n for skins/concerts; `SettingsPanel` migrated to native HTML5 `<dialog>` (`showModal`, `::backdrop`, focus trap).
- **Hardening Batches 1–3 (post `architecture-review`):**
  - `t` split out of `AppContext` (merged in `useApp()`); 8 routes lazy-loaded with `React.lazy`/`Suspense` + `ErrorBoundary` + `NotFound`.
  - `data/public.js` getter-only contract for future AI tool-calling; `filterGames()` O(1) bucket lookup; video `preload="none"`.
  - Split `components.css` & `pages.css` into per-component/per-page CSS modules + shared `.diva-flip-card` primitive.
- **Independent Read-Only Audit & Repo/Docs Normalization:**
  - Completed full FE/UX/A11y/Security/Repo audit; created [`master_roadmap.md`](./master_roadmap.md) (`P0`–`P3`) and `backend/.env.example`.
  - Synchronized `AGENTS.md`, `CURRENT_PROG.md`, `README.md`, `backend/README.md`, `.gitignore`, removed broken archive scripts, and aligned `origin/main` & `origin/master`.

## Current Task

- **Ready for `P0` — Hardening Sprint** (`P0-M1` → `P0-M2` → `P0-M3`), then **`P1` — Spring Boot 3 + Gemini Chat Proxy (`POST /api/chat` & `/chat`)**.
- Detailed milestone scope, acceptance criteria, and phase diagram live in [`master_roadmap.md`](./master_roadmap.md).
- **Strategy guardrail (agreed):** One flagship monorepo showcasing 3 layers (*Product SPA / Java Spring Boot Systems Core / Gemini Tool-Calling AI Agent*). Ship `P0` hardening + `P1` chat proxy before community features (`P3`).

## Known Bugs / Pending

- **Tracked in [`master_roadmap.md`](./master_roadmap.md) (`P0` Hardening Sprint):**
  - `npm audit` CVEs (`react-router-dom`, `i18next`, `vite`).
  - Runtime/perf defects: `<ErrorBoundary>` not resetting on route change, `<video onError>` on `<video>` instead of `<source>`, idle 60–144 FPS rAF burn in `useCanvasParticles` (`burst` mode), unvalidated `diva-accent`/`diva-theme` storage reads, `Home.jsx` imperative `querySelectorAll('.card')`, eager `Topbar` importing `data/index.js` barrel, redundant `useParticles.js`.
  - UX/A11y defects: Google Fonts missing `vietnamese` subset, `SettingsPanel.jsx:75` `data-theme={th}` hover bug, Light-mode contrast failures on 36 FlipCards & accent/muted tokens, mobile `.topbar-nav.open` clipping 7th link & 320px 2-col card crush, positive `tabIndex={i+1}` in `GalleryPreview.jsx`, bare `NotFound.jsx`, stale `Producers.jsx:46` hint & `concerts.js` ordering/URL.
  - Infrastructure: Vite `/api` proxy, `services/apiClient.js`, and Vitest unit/regression baseline.
- **Backend (`backend/src`):** Currently empty (`0` Java files); scaffolding starts in `P1`.
- **Deferred / Post-MVP (tracked in `P2`/`P3` of [`master_roadmap.md`](./master_roadmap.md)):**
  - Move `~666.6 MiB` `.mp4` media from `frontend/public/media/` to Cloudflare R2/CDN before production deploy.
  - Create `DESIGN.md` + deep `unslop` visual polish + SPA rewrite/CSP/CI.
  - `M2-followup`: Video playback `currentTime` restore via `sessionStorage`; optional `ThemeProvider` split; optional proper-noun i18n.
  - Community stack (`P3`): PostgreSQL JPA, Steam OpenID, Posts/Comments, Leaderboard/Scores.
