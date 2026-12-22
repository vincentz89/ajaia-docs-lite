# Submission Summary — Ajaia Docs Lite

- **Candidate:** Cris Vincent R. Castro
- **Live Application URL:** `https://ajaia-docs-lite-vincent.vercel.app/`
- **GitHub Repository:** `https://github.com/vincentz89/ajaia-docs-lite`
- **Walkthrough Video (Loom):** `https://www.loom.com/share/69189ce674e34f4f91f6705a5b241487`

## Seeded Demo Credentials

Password for all demo accounts: `AjaiaDemo2026!` (or click any seeded account card on `/login`).

- **Alice Reyes:** `alice@ajaia-demo.test` (Owner of *Q1 Product Launch Brief* and *AI Workflow Checklist (Private)*)
- **Bob Santos:** `bob@ajaia-demo.test` (Editor on *Q1 Product Launch Brief*; Owner of *Customer Onboarding Runbook*)
- **Carol Lim:** `carol@ajaia-demo.test` (Viewer on *Q1 Product Launch Brief*)

## 2-Minute Reviewer Verification Flow

1. Open `https://ajaia-docs-lite-vincent.vercel.app/` and sign in as **Alice Reyes**.
2. Create a new document (or open an existing one), apply H1/H2/H3, Bold, Italic, Underline, and lists, press **Save** (`Ctrl/Cmd + S`), and refresh (`F5`) to confirm PostgreSQL persistence.
3. Click **Import .txt / .md** on the dashboard to test `.txt`/`.md` conversion (and observe rejection of unsupported extensions like `.docx`/`.pdf` or safe plain-text rendering of `<script>` tags).
4. Copy the URL of **AI Workflow Checklist (Private)**, open an Incognito window, and sign in as **Bob Santos**:
   - Open *Q1 Product Launch Brief* → verify **Editor** access (can edit/save content; cannot rename, delete, or manage shares).
   - Navigate to Alice's private checklist URL → verify server-enforced **Access denied (`403`)**.
5. Sign out in Incognito and sign in as **Carol Lim**:
   - Open *Q1 Product Launch Brief* → verify **View-only** banner, no formatting toolbar, and no Save action.

## What Was Prioritized vs. Scoped Out

- **Prioritized:** Clean UX, deterministic PostgreSQL persistence, real password hashing + signed HTTP-only cookies, strict server-side authorization (`owner`/`editor`/`viewer`), XSS-safe Markdown/text import, unit test coverage, and live Vercel + Neon deployment.
- **Scoped Out (Documented in `ARCHITECTURE.md`):** Real-time multi-cursor CRDT sync (Yjs/WebSockets), binary `.docx`/`.pdf` parsing, and full version history.