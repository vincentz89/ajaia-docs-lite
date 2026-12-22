# AI-Assisted Engineering Workflow

This project was built using a structured, verification-first AI workflow inside a strict 4–6 hour delivery timebox.

## 1. Tooling Strategy & Mid-Build Pivot

- **Primary Plan vs. Pragmatic Pivot:** My initial plan was to scaffold in VS Code with Claude Code while using Gemini as an architectural and QA collaborator. When Claude Code hit an authentication refusal at kickoff, I timeboxed troubleshooting to ~3 minutes and immediately pivoted to a guided batch-build workflow (Gemini for scoped module generation and code review, manual editing/verification in VS Code, and local terminal validation) so the delivery timeline stayed protected.
- **Batching for Reviewability:** Rather than asking for an entire opaque codebase in one shot, the build was split into three verifiable batches:
  1. Config, PostgreSQL schema, idempotent seed script, and core `src/lib/*` modules
  2. REST API routes and Vitest unit tests
  3. UI pages, Tiptap editor, and upload/share modals

## 2. Constraints Set Upfront (Preventing Common AI Failure Modes)

- **Pinned Compatible Major Versions:** Explicitly pinned Next.js 15, React 19, Tiptap v2, Zod v3, and Tailwind v3 in `package.json` to avoid breaking API drift across generated code (e.g., Tailwind v4 config changes or Zod v4 schema differences).
- **Tiptap SSR Safety:** Configured `immediatelyRender: false` on `useEditor` and explicit `.ProseMirror` heading/list styles in `src/app/globals.css` so formatting renders reliably without requiring extra typography plugins.
- **No Raw HTML Import Pipeline:** Directed the file import design to emit Tiptap JSON AST nodes directly rather than HTML strings, eliminating XSS risks by construction.
- **Explicit Server-Side Authz Layer:** Isolated permission logic into pure functions (`src/lib/authz.ts`) so both API routes and unit tests share one source of truth.

## 3. Issues Caught & Resolved Manually

1. **Terminal Paste-Buffer Truncation on Windows Git Bash:** Pasting multi-file heredocs directly into Git Bash corrupted output; switched to creating empty files with `touch` and pasting individual files in VS Code.
2. **TypeScript Side-Effect CSS Import Error:** `layout.tsx` flagged `./globals.css` before `next-env.d.ts` existed; added `src/css.d.ts` (`declare module "*.css";`) so `tsc --noEmit` passes cleanly even on a fresh checkout.
3. **Zero-Byte Route Files Caught by `next build`:** `tsc --noEmit` initially passed while two newly touched Next.js route pages were still empty; `next build` caught the missing module exports, and I ran `find src tests -type f -size 0` to guarantee zero unpopulated files remained.
4. **Database Schema & Idempotent Seeding:** Running `npm run db:seed` immediately surfaced `42P01: relation "users" does not exist` because the schema had not yet been applied to the Neon instance. Applied `sql/schema.sql` directly against the `.env.local` connection string and verified idempotency by running `npm run db:seed` twice consecutively.
5. **Git Hygiene Before First Commit:** Spotted `10k+` untracked files before staging because `.gitignore` was missing. Added `.gitignore` (excluding `node_modules/`, `.next/`, `.env*.local`, `*.tsbuildinfo`, `next-env.d.ts`, and scratch `AI_NOTES.md`), verified `git diff --cached --name-only` contained zero secrets, and pushed a clean 40-file commit.
6. **Production Environment Variable Verification on Vercel:** Live smoke testing caught the demo login fallback prompt (`Enter the demo password configured for this environment.`) when `DEMO_USER_PASSWORD` was not yet applied to the live deployment; fixed the Vercel Production env vars, redeployed, and verified end-to-end.

## 4. Automated & Manual Verification Performed

- **Automated Unit Tests (`npm test`):** 10/10 passing across `tests/authz.test.ts` (4 tests covering Owner, Editor, Viewer, Unshared/Unauthenticated matrix) and `tests/import-parser.test.ts` (6 tests covering extension/size/binary validation, filename title derivation, Markdown conversion, and inert `<script>` handling).
- **Static & Build Checks:** `npm run typecheck` and `npm run build` both passing with zero errors.
- **Live Production Smoke Tests (Vercel + Neon):** Verified seeded sign-in, document creation, rich-text formatting and reload persistence, `.txt`/`.md` import + XSS safety + unsupported file rejection, and cross-account sharing/authorization (`Editor` edit-only, `Viewer` read-only, and `403 Access denied` on private documents).