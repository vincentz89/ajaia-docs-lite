# Ajaia Docs Lite

A lightweight, full-stack collaborative document editor built with Next.js (App Router), TypeScript, Tailwind CSS, Tiptap, and PostgreSQL (Neon).

- **Live Demo:** `https://ajaia-docs-lite-vincent.vercel.app/`
- **Repository:** `https://github.com/vincentz89/ajaia-docs-lite`
- **Walkthrough Video:** `https://www.loom.com/share/69189ce674e34f4f91f6705a5b241487`

## Core Features

- **Authentication & Sessions:** Email/password login backed by salted `scrypt` password hashes and HMAC-SHA256 signed HTTP-only session cookies (`SameSite=Lax`, `Secure` in production), plus one-click seeded demo sign-in.
- **Document Workspace:** Separated **My Documents** and **Shared with Me** views with ownership badges, collaborator counts, import source tags, and owner-only deletion.
- **Rich-Text Editor (Tiptap):** Supports Normal text, Heading 1–3, Bold, Italic, Underline, Bulleted lists, Numbered lists, inline owner title editing, `Ctrl/Cmd + S` save shortcut, unsaved-change tracking, and reload persistence.
- **Safe File Import (`.txt` / `.md`):** Upload plain UTF-8 `.txt` or `.md` files (max 1 MB). Markdown headings, bold/italic marks, and lists are parsed directly into structured Tiptap JSON nodes while raw HTML/script tags remain inert plain text.
- **Role-Based Sharing & Server-Side Authz:** Owners can grant, update, or revoke `editor` and `viewer` access per collaborator. Every document and sharing API route enforces server-side permission checks (`401`/`403`).

## Demo Accounts

Default password (configured via `DEMO_USER_PASSWORD`): `AjaiaDemo2026!`

| User | Email | Seeded Access |
| :--- | :--- | :--- |
| Alice Reyes | `alice@ajaia-demo.test` | Owner of *Q1 Product Launch Brief* & *AI Workflow Checklist (Private)*; Viewer on Bob's *Customer Onboarding Runbook* |
| Bob Santos | `bob@ajaia-demo.test` | Editor on Alice's *Q1 Product Launch Brief*; Owner of *Customer Onboarding Runbook* |
| Carol Lim | `carol@ajaia-demo.test` | Viewer (read-only) on Alice's *Q1 Product Launch Brief* |

## Tech Stack

- **Framework:** Next.js 15 (App Router), React 19, TypeScript 5
- **Styling & Icons:** Tailwind CSS 3, Lucide React
- **Rich-Text Editor:** Tiptap v2 (`@tiptap/react`, `@tiptap/starter-kit`, `@tiptap/extension-underline`)
- **Database:** PostgreSQL via `pg` (hosted on Neon)
- **Validation & Testing:** Zod v3, Vitest v3

## Local Setup

### 1. Install dependencies
```bash
npm install