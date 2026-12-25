# Project DIVA Web — Master Roadmap

> **Single Source of Truth** cho kế hoạch phát triển tiếp theo (**forward-looking**).
> Quy ước: chỉ giữ các giai đoạn/milestone chưa hoàn tất; khi hoàn thành mốc nào thì gỡ khỏi file này và ghi nhận vào [`CURRENT_PROG.md`](./CURRENT_PROG.md).

```mermaid
flowchart TD
    P0["P0: Hardening Sprint (FE Runtime, A11y, Security & Test Base)"]
    P0M1["P0-M1: Upgrade deps & patch npm audit CVEs"]
    P0M2["P0-M2: Fix runtime/perf bugs & broken UX/A11y"]
    P0M3["P0-M3: Vite /api proxy, apiClient & Vitest baseline"]
    P1["P1: Spring Boot 3 Backend & Gemini Chat Agent (/chat)"]
    P2["P2: Production Media (R2/CDN), DESIGN.md & CI/CSP"]
    P3["P3: Community Expansion (PostgreSQL, Steam OpenID, Posts, Leaderboard)"]

    P0 --> P0M1 --> P0M2 --> P0M3 --> P1 --> P2 --> P3
```

---

## `P0` — Hardening Sprint (Vá lỗi thật trước khi làm Backend)

Mục tiêu: xử lý gọn các lỗi bảo mật, runtime, hiển thị/A11y gãy thật từ đợt independent audit và chuẩn bị sẵn cửa nối API + lưới test nền trước khi khởi tạo Spring Boot.

### `P0-M1` — Vá CVE chuỗi cung ứng (`npm audit`)
- Nâng cấp `react-router-dom`, `i18next`, `vite` trong `frontend/package.json` và `package-lock.json` để xử lý sạch toàn bộ lỗ hổng báo bởi `npm audit`.
- Chạy `npm audit`, `npm run lint`, `npm run build` để xác nhận không phát sinh breaking change.

### `P0-M2` — Vá lỗi Runtime/Perf & UX/A11y gãy thật khi demo
- **Runtime & Performance:**
  - Sửa `<ErrorBoundary>` reset theo route (`key={location.pathname}`), bọc toàn bộ shell (`Topbar` + `SettingsPanel`), và reset lỗi khi nhấn nút về Home.
  - Chuyển `onError` sang thẻ `<source>` (hoặc `src` trực tiếp trên `<video>`) trong `SkinAndSong.jsx` và `VersionAndGameplay.jsx` để fallback `video_load_error` thực sự kích hoạt.
  - Dừng vòng lặp `requestAnimationFrame` khi mảng hạt rỗng ở `useCanvasParticles` (`mode: 'burst'`), kiểm tra null `ctx`, tránh nhân đôi rAF khi `visibilitychange`.
  - Allowlist giá trị `localStorage` cho `diva-accent` (mã hex hợp lệ) và `diva-theme` (`dark` | `light`).
  - Loại bỏ `document.querySelectorAll('.card')` ở `Home.jsx`.
  - Tách `Topbar.jsx` import trực tiếp `../data/navLinks` để trả lại đúng route-level code splitting (không kéo toàn bộ barrel `data/index.js` vào entry chunk).
  - Xóa `hooks/useParticles.js` dư thừa (gọi thẳng `useCanvasParticles` mặc định).
- **UX, Contrast, Font tiếng Việt & A11y:**
  - Thay Google Fonts sang cặp hỗ trợ đầy đủ dấu tiếng Việt (`vietnamese` subset) thay cho `Cinzel Decorative` / `Rajdhani` đang vỡ dấu trên `vi.json`.
  - Sửa bug `<button data-theme={th}>` tại `SettingsPanel.jsx:75` (tránh kích hoạt nhầm selector `[data-theme="light"]` làm chữ tàng hình khi hover ở Dark mode).
  - Vá tương phản Light mode đạt chuẩn WCAG AA cho toàn bộ 36 `FlipCard` (`.char-name-overlay`, `.skin-name-overlay`), `--cyan`, `--gold`, `--muted` và màu accent nhân vật.
  - Nới `.topbar-nav.open` `max-height` để không cắt link thứ 7 (`Concerts & Live`) trên mobile; xử lý layout mobile `320–480px` để tránh tràn Topbar và tránh bẹp 2 cột `.char-grid`.
  - Bỏ positive `tabIndex={i + 1}` tại `GalleryPreview.jsx:35` và đặt `<figcaption>` đúng chuẩn trong `<figure>`.
  - Bổ sung i18n, `<main>`, `<Footer />` và nút quay về Home cho `NotFound.jsx`.
  - Sửa copy sai thực tế tại `Producers.jsx:46` và sửa thứ tự năm / đường dẫn tour trong `data/concerts.js`.

### `P0-M3` — Cửa nối API & Lưới kiểm thử nền (YAGNI)
- Thêm `server.proxy` chuyển `/api` ➔ `http://localhost:8080` trong `frontend/vite.config.js`.
- Tạo `frontend/src/services/apiClient.js` gọn (`fetch` + `AbortSignal.timeout` + chuẩn hóa lỗi HTTP/JSON) sẵn sàng cho `/chat`.
- Cài `vitest` và viết bộ smoke/regression test nền cho `utils/storage.js`, `filterGames()`, validator allowlist (`diva-theme` / `diva-accent`) và `services/apiClient.js`.
- *Nguyên tắc YAGNI:* Giữ nguyên 7 trang showcase đọc từ catalog tĩnh, không ép sang gọi async giả.

---

## `P1` — Backend Java Spring Boot 3 + Gemini Chat Agent (`POST /api/chat` & `/chat`)

Mục tiêu: xây dựng lớp Backend Java và tính năng AI flagship đầu tiên trên sản phẩm thật.

- **Backend (`backend/`):**
  - Khởi tạo Spring Boot 3.x (Java 17/21, Maven) theo kiến trúc phân lớp `controller -> service -> client/repository`, dùng DTO + Jakarta Bean Validation + `@ControllerAdvice` (`GlobalExceptionHandler`).
  - Xây dựng `POST /api/chat` đóng vai trò proxy gọi **Gemini API** hoàn toàn phía server (`GEMINI_API_KEY` nạp qua biến môi trường cục bộ, tuyệt đối không lộ lên Frontend).
  - Áp dụng CORS allowlist (`CORS_ALLOWED_ORIGIN`), giới hạn độ dài prompt, timeout, và rate limiting cơ bản.
  - Viết unit/slice test (JUnit 5 + MockMvc) cho controller/service và kiểm tra luồng lỗi.
- **Frontend (`frontend/src/features/chat/` & route `/chat`):**
  - Tạo route `/chat` với đủ 4 trạng thái UI chuẩn (`Loading / Error / Empty / Success`), hỗ trợ hủy request (`AbortController`) và render câu trả lời an toàn chống XSS.
  - Kết nối Tool-Calling qua giao diện đọc-chỉ [`frontend/src/data/public.js`](./frontend/src/data/public.js) (hoặc đồng bộ catalog sang Java service).
  - Áp dụng **Hybrid System Prompt 3 tầng:**
    - *Tier 1:* Câu hỏi về catalog trên site (nhân vật, game, bài hát, concert...) ➔ bắt buộc gọi tool, không bịa dữ liệu.
    - *Tier 2:* Kiến thức chung về Vocaloid / Project DIVA ➔ trả lời có ranh giới rõ ràng.
    - *Tier 3:* Chủ đề ngoài phạm vi ➔ từ chối lịch sự.

---

## `P2` — Production Media & Design System

Mục tiêu: sẵn sàng triển khai production công khai, tối ưu tài nguyên và nâng chất lượng giao diện có hệ thống.

- **Media & Git Hygiene:** Di chuyển `~666.6 MiB` video `.mp4` từ `frontend/public/media/` lên Object Storage / CDN (Cloudflare R2 hoặc S3) và dọn lịch sử nặng trước khi deploy static hosting.
- **Design System & Visual Polish:** Soạn [`DESIGN.md`](./DESIGN.md) tại root làm nguồn chuẩn token (màu sắc Dark/Light, typography, spacing lưới 4px, radius lồng nhau, component tokens) và thực hiện 1 lượt polish `unslop` sâu (tắt các animation trang trí lặp vô tận, đồng bộ `:focus-visible` & `prefers-reduced-motion`).
- **Deploy & CI Hardening:** Thêm cấu hình SPA rewrite (tránh 404 khi F5 deep-link), security headers (CSP, `X-Content-Type-Options`, `Referrer-Policy`), và GitHub Actions CI chạy tự động `lint` + `test` + `build` cho cả Frontend & Backend.

---

## `P3` — Mở rộng cộng đồng (Sau MVP)

Mục tiêu: mở rộng sang nền tảng cộng đồng đầy đủ sau khi MVP `FE + Spring Boot + Gemini Chat` đã vận hành ổn định.

- **Cơ sở dữ liệu:** PostgreSQL + Spring Data JPA (Hibernate) + Flyway/Liquibase migrations.
- **Xác thực:** Spring Security + JWT (Refresh Token Rotation) + Steam OpenID.
- **Tính năng cộng đồng:** Bài viết & bình luận (`Posts` / `Comments` phân trang cursor-based), bảng xếp hạng & tải điểm (`Leaderboard` / `Scores`), upload ảnh an toàn với UUID key.
