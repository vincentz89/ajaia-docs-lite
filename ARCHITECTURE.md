---

#### 2. `ARCHITECTURE.md`
```markdown
# Architecture & Design Decisions

## 1. System Overview

Ajaia Docs Lite is a monolith Next.js App Router application deployed on Vercel with Neon PostgreSQL as the primary persistence layer.

- **Server Components (`/`, `/login`, `/documents/[id]`):** Verify session cookies server-side via `getSession()` before rendering client workspaces or redirecting unauthenticated users.
- **API Route Handlers (`src/app/api/**`):** Handle authentication, document CRUD, file import parsing, and collaborator sharing. All mutating and reading endpoints validate inputs with Zod (`src/lib/validation.ts`) and enforce role checks via pure authorization helpers (`src/lib/authz.ts`).
- **Client Surfaces (`src/components/**`):** Handle interactive rich-text editing (Tiptap), optimistic feedback, unsaved-change warnings, and modal workflows (upload and sharing).

## 2. Data Model (`sql/schema.sql`)

Three normalized PostgreSQL tables with UUID primary keys (`pgcrypto`) and cascading deletes:

- **`users`**: `id`, `email` (unique), `name`, `password_hash`, `created_at`
- **`documents`**: `id`, `owner_id` (FK → `users.id`), `title`, `content_json` (`JSONB` storing Tiptap document structure), `source_filename` (nullable metadata for imported files), `created_at`, `updated_at`
- **`document_shares`**: `id`, `document_id` (FK → `documents.id`), `shared_with_user_id` (FK → `users.id`), `role` (`CHECK (role IN ('viewer', 'editor'))`), `created_at`, with `UNIQUE (document_id, shared_with_user_id)`

Indexes on `documents(owner_id)`, `documents(updated_at DESC)`, `document_shares(shared_with_user_id)`, and `document_shares(document_id)` keep dashboard listing and access lookups fast.

## 3. Authentication & Session Security

- **Password Storage (`src/lib/password.ts`):** Uses Node's built-in `crypto.scryptSync` with a random 16-byte per-user salt (`salt:derivedHex`) and constant-time verification via `crypto.timingSafeEqual`.
- **Session Cookies (`src/lib/session.ts`):** Stateless HMAC-SHA256 signed tokens (`base64url(payload).signature`) stored in an HTTP-only cookie (`ajaia_docs_session`, `SameSite=Lax`, `Secure` in production, 7-day expiry). Signature verification uses `crypto.timingSafeEqual`.
- **Lazy Environment Access (`src/lib/db.ts`, `src/lib/session.ts`):** Database pools and session secrets are initialized lazily at request time rather than module import time so `next build` succeeds cleanly in CI/Vercel without requiring runtime DB connections during static analysis.

## 4. Server-Side Authorization Matrix (`src/lib/authz.ts`)

UI controls adapt to the user's role, and every API route independently enforces the same rules:

| Action | Owner | Editor | Viewer | Unshared / Anon |
| :--- | :---: | :---: | :---: | :---: |
| View document (`GET /api/documents/[id]`) | Yes | Yes | Yes | `403` / `401` |
| Edit content (`PATCH contentJson`) | Yes | Yes | `403` | `403` / `401` |
| Rename title (`PATCH title`) | Yes | `403` | `403` | `403` / `401` |
| Delete document (`DELETE`) | Yes | `403` | `403` | `403` / `401` |
| Grant / Update / Revoke shares | Yes | `403` | `403` | `403` / `401` |

## 5. Safe File Import & XSS Prevention (`src/lib/import-parser.ts`)

- **Validation:** Both client and server enforce `.txt` / `.md` extension allowlists, non-empty size, a strict 1 MB cap, and null-byte rejection to block binary uploads masquerading as text.
- **Structured Parsing Without Raw HTML:** Rather than converting Markdown to HTML and passing it through `dangerouslySetInnerHTML`, the parser maps Markdown headings (`#`–`###`), bullet/ordered lists, and inline `**bold**` / `*italic*` tokens directly into Tiptap `JSONContent` nodes. Raw HTML such as `<script>alert(1)</script>` is emitted strictly as `{ type: "text", text: "..." }` and rendered as inert text by ProseMirror.

## 6. Tradeoffs & Future Production Enhancements

- **Last-Write-Wins Persistence vs. Real-Time CRDTs:** Intentional MVP tradeoff to prioritize reliable PostgreSQL persistence, clean authorization, and testable APIs within the 4–6 hour window. Next step for real-time multi-cursor editing would be Yjs + a WebSocket sync provider (e.g., Hocuspocus) with periodic snapshots into `documents.content_json`.
- **Stateless Sessions vs. Revocable Session Store:** HMAC-signed cookies avoid an extra DB lookup per request; for enterprise revocation, a `sessions` table or Redis blocklist can be added behind `getSession()`.
- **Expanded File Formats:** `.docx` / `.pdf` import was intentionally excluded to keep parsing deterministic, lightweight, and free of heavy binary parsers during the timebox.