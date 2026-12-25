# Backend Architecture — Project DIVA Web (Java Spring Boot 3)

> Status: `backend/src/` is not scaffolded yet. Implementation begins in **`P1`** (see [`../master_roadmap.md`](../master_roadmap.md)).

## Strategy & Phasing

Backend development is deliberately phased to ship a real, secure **Java + AI** vertical slice first instead of building an oversized social platform up front:

- **Phase 1 (`P1` — Priority MVP): Spring Boot 3 + Gemini Chat Proxy (`POST /api/chat`)**
  - Host all Gemini API calls server-side so API keys never reach the React bundle.
  - Enforce prompt validation, CORS allowlist, request timeout, rate limiting, and uniform error responses.
  - Support Hybrid 3-Tier system prompting & catalog tool-calling grounded in Project DIVA data.
- **Phase 3 (`P3` — Post-MVP Community Expansion):**
  - PostgreSQL + Spring Data JPA, Spring Security + JWT (Refresh Token Rotation), Steam OpenID, Posts/Comments (cursor-based pagination), and Leaderboard/Score uploads.

---

## Tech Stack

- **Phase 1 (MVP):** Java 17/21, Spring Boot 3.x (Web, Validation), Maven, Gemini REST client (`RestClient`/`WebClient`), JUnit 5 + MockMvc.
- **Phase 3 (Expansion):** PostgreSQL, Spring Data JPA (Hibernate), Flyway, Spring Security + JWT + Steam OpenID, Cloud Object Storage.

---

## Planned Folder Structure (`P1` MVP)

```text
backend/
├── pom.xml
├── .env.example
├── README.md
└── src/
    ├── main/
    │   ├── java/com/projectdiva/
    │   │   ├── ProjectDivaApplication.java
    │   │   ├── config/        # CORS allowlist, Gemini client properties, timeouts
    │   │   ├── controller/    # ChatController (POST /api/chat), HealthController
    │   │   ├── dto/           # ChatRequest, ChatResponse, ApiErrorResponse
    │   │   ├── exception/     # GlobalExceptionHandler (@ControllerAdvice)
    │   │   ├── service/       # ChatService, GeminiProxyService, CatalogToolService
    │   │   └── repository/    # Added in P3 (Spring Data JPA)
    │   └── resources/
    │       └── application.yml
    └── test/
        └── java/com/projectdiva/   # Controller MockMvc & Service unit tests
```

---

## Planned API Endpoints

### `P1` — Gemini Chat Proxy (Priority)
- `GET  /api/health` — Liveness/readiness check
- `POST /api/chat` — Accepts validated user prompt + bounded conversation history, invokes Gemini with 3-tier system prompt & catalog context/tools, returns structured assistant response

### `P3` — Community & Scores (Deferred Post-MVP)
- `POST /api/auth/steam/login` & `GET /api/auth/steam/callback` — Steam OpenID login
- `POST /api/auth/refresh` — JWT refresh token rotation
- `GET/PUT /api/me` — Authenticated user profile
- `GET/POST /api/posts`, `GET /api/posts/:id`, `POST /api/posts/:id/comments` — Cursor-paginated feed & comments
- `GET /api/leaderboard?songId=&difficulty=`, `POST /api/scores/upload` — Score submissions & rankings

---

## Security & Reliability Guardrails

- **No client-side secrets:** `GEMINI_API_KEY` stays strictly in server environment variables (never `VITE_*`).
- **Strict validation:** Jakarta Bean Validation on all DTOs (max prompt length, bounded history size).
- **Uniform errors:** `@ControllerAdvice` maps upstream timeouts, 429 rate limits, and validation errors to clean JSON (never leak stack traces or API keys).
- **CORS:** Explicit origin allowlist from `CORS_ALLOWED_ORIGIN` (no wildcard `*` with credentials).
- **Abuse protection:** Per-IP rate limiting and upstream request timeouts on `POST /api/chat`.

---

## Local Environment Variables

1. Copy `backend/.env.example` to `backend/.env` locally (never commit `backend/.env` — root `.gitignore` ignores `.env`).
2. Fill in your local values:

```dotenv
GEMINI_API_KEY=your_gemini_api_key_here
PORT=8080
CORS_ALLOWED_ORIGIN=http://localhost:5173
```
