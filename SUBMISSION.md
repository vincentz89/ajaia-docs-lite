# Submission Summary — Ajaia Docs Lite

- **Candidate:** Cris Vincent R. Castro
- **Live Application URL:** `https://ajaia-docs-lite-vincent.vercel.app/`
- **GitHub Repository:** `https://github.com/vincentz89/ajaia-docs-lite`
- **Walkthrough Video (Loom):** `https://www.loom.com/share/69189ce674e34f4f91f6705a5b241487`
- **Screenshots Folder (Google Drive):** `https://drive.google.com/drive/folders/1XKEs1tNFFhjDnuV9wlp_UpljNOjdJpIT?usp=sharing`

## Seeded Demo Credentials

Password for all seeded demo accounts: `AjaiaDemo2026!` (one-click demo sign-in cards are also available on `/login`).

| User | Email | Seeded Access |
| :--- | :--- | :--- |
| Alice Reyes | `alice@ajaia-demo.test` | Owner of *Q1 Product Launch Brief* and *AI Workflow Checklist (Private)*; Viewer on *Customer Onboarding Runbook* |
| Bob Santos | `bob@ajaia-demo.test` | Editor on *Q1 Product Launch Brief*; Owner of *Customer Onboarding Runbook* |
| Carol Lim | `carol@ajaia-demo.test` | Viewer (read-only) on *Q1 Product Launch Brief* |

## Screenshots Included (Google Drive Folder)

- Login page with seeded demo account cards
- Alice's dashboard showing separated **My Documents** and **Shared with Me** sections
- Rich-text editor showing H1–H3, Bold, Italic, Underline, lists, and saved status
- Imported `.md` document showing safe Markdown parsing with `<script>` rendered as plain text
- Share modal displaying Owner, Editor, and Viewer role assignments
- Carol's read-only Viewer state (no formatting toolbar or Save button)
- Bob's server-enforced **Access denied (`403`)** screen on Alice's private document URL

## 2-Minute Reviewer Verification Flow

1. Open `https://ajaia-docs-lite-vincent.vercel.app/` and sign in as **Alice Reyes**.
2. Create or open a document, apply H1/H2/H3, Bold, Italic, Underline, and lists, press **Save** (`Ctrl/Cmd + S`), and refresh (`F5`) to confirm PostgreSQL persistence.
3. Click **Import .txt / .md** on the dashboard to test `.txt`/`.md` conversion (and optionally test unsupported file rejection such as `.docx`/`.pdf` or safe plain-text rendering of `<script>` tags).
4. Copy the URL of **AI Workflow Checklist (Private)**, open an Incognito window, and sign in as **Bob Santos**:
   - Open *Q1 Product Launch Brief* → verify **Editor** access (can edit/save content; cannot rename, delete, or manage shares).
   - Navigate to Alice's private checklist URL → verify server-enforced **Access denied (`403`)**.
5. Sign out in Incognito and sign in as **Carol Lim**:
   - Open *Q1 Product Launch Brief* → verify **View-only** banner, no formatting toolbar, and no Save action.

## Verification & Quality Checks

- **Automated Unit Tests (`npm test`):** 10/10 passing across `tests/authz.test.ts` (4 tests) and `tests/import-parser.test.ts` (6 tests).
- **Typecheck & Build:** `npm run typecheck` and `npm run build` both passing with zero errors.
- **Production Smoke Tests:** Verified live on Vercel + Neon PostgreSQL across auth/session persistence, formatting reload, `.txt`/`.md` import + XSS safety, and cross-account authorization (`owner` / `editor` / `viewer` / `403`).

## What Was Prioritized vs. Scoped Out

- **Prioritized:** Clean UX, deterministic PostgreSQL persistence, salted `scrypt` password hashing with HMAC-SHA256 signed HTTP-only cookies, strict server-side authorization (`owner`/`editor`/`viewer`), XSS-safe Markdown/text import into Tiptap JSON, unit test coverage, and live Vercel + Neon deployment.
- **Scoped Out (Documented in `ARCHITECTURE.md`):** Real-time multi-cursor CRDT sync (Yjs/WebSockets), binary `.docx`/`.pdf` parsing, and full version history.

## Repository Documentation

- `README.md` — Features, tech stack, local setup, and API overview
- `ARCHITECTURE.md` — Data model, security controls, authz matrix, and tradeoffs
- `AI_WORKFLOW.md` — AI-assisted build workflow, guardrails, issues caught, and verification notes