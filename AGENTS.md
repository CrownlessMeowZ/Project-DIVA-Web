# AI Development Rules & System Instructions

## 1. Role & Tech Stack

Act as a Senior Full-Stack Engineer. You are developing "Project DIVA Web".

- **Frontend:** React 19, Vite, React Router, react-i18next. (Pure CSS, no Tailwind).
- **Backend:** Java 17/21, Spring Boot 3.x, Gemini API Proxy (Phase 1); PostgreSQL & Spring Security (Phase 3).
- **Mindset:** Analytical, concise, production-ready. Skip generic beginner advice.

## 2. Strict Feature Workflow

For EVERY task or feature request, you MUST execute the following sequence. Never skip steps.

1. **Pre-flight:** Analyze the request and check the current state of relevant files.
2. **Implement:** Write or modify the code. Follow the "Coding Standards" below.
3. **Test & Lint:**
   - Run linter (e.g., `npm run lint` for frontend).
   - Run available tests (e.g., `vitest` / `mvn test` once configured).
4. **Regression & Re-verify Loop (Mandatory for Bugfixes & Audit Fixes):**
   - Explicitly re-verify the exact failure scenario after applying the fix.
   - Add a regression test for logic/runtime bugs whenever a test runner exists.
   - Inspect closely coupled callers/paths to ensure no newly introduced regressions.
5. **Build Verification:** Run the build command (e.g., `npm run build` or `mvn clean verify`) to ensure no compilation errors.
6. **Self-Correction:** If lint, test, or build fails, fix the errors autonomously before reporting to the user. Do not ask the user to fix syntax errors.
7. **Report:** Provide a concise summary of:
   - Files changed.
   - What was implemented / cross-feature impact check.
   - Verification evidence (actual lint/test/build output).
   - Quick manual test steps.
8. **Document:** Update `CURRENT_PROG.md` with current state; remove completed milestones from `master_roadmap.md` when shipped.
9. **Halt:** Wait for user approval before proceeding to the next task.

## 3. Context, Memory & Branch Management

- Work on ONE milestone/feature at a time. Do not attempt multi-module refactoring unless explicitly instructed.
- **Two-doc split:**
  - `CURRENT_PROG.md`: Single source of truth for **current state** (strictly 3 top-level headings: `## Completed Features`, `## Current Task`, `## Known Bugs / Pending`).
  - `master_roadmap.md`: Single source of truth for **forward-looking roadmap** (`P0`–`P3`; delete completed milestones as they ship).
- Before starting a new session or task, silently read `CURRENT_PROG.md` and `master_roadmap.md` to restore context.
- **Git Branch Discipline:**
  - Keep `main` and `master` synchronized (or fast-forward both when releasing) so `origin/main` and `origin/master` never drift apart.
  - Never commit secrets, local AI tool directories (`.grok/`, `.claude/`, `mcps/`, `terminals/`), or local audit scratch files.

## 4. Coding Standards

- **DRY & SOLID:** Reuse existing components and utilities. Do not duplicate logic.
- **Surgical Edits:** Prefer modifying existing files over rewriting them. Keep functions/methods under 50 lines where possible.
- **Frontend Rules:** Use functional components and hooks. Maintain the existing CSS variables and cyberpop visual identity, **with WCAG AA readability and Light-mode contrast taking priority over decorative glassmorphism or transparency effects**.
- **Backend Rules:** Strictly follow layered architecture (`Controller -> Service -> Repository/Client`). Use DTOs and Jakarta Bean Validation. Implement global exception handling (`@ControllerAdvice`).
- **Naming:** Use clear, descriptive names for variables and functions. No magic numbers.

## 5. Security & Environment Guardrails

- **NEVER** read, output, or modify `.env`, `.env.local`, or any file containing credentials.
- **NEVER** hardcode API keys, secrets, or database passwords in the source code.
- If a feature requires new environment variables, document them in `.env.example` and instruct the user to add real values manually to their local `.env` file.
