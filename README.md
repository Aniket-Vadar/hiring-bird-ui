# Hiring Brid — Frontend UI

**Author:** Aniket Vadar

Modern Next.js 16 chat and workspace interface for **Hiring Brid**, an AI-powered career advancement and interview-preparation platform.

## Features
- **Career Agent Workspace:** Split-pane chat + live workspace for managing CVs, job descriptions, tailored resumes, interview prep docs, and battlecards.
- **Analytics Agent View:** Interactive Plotly charts and usage/cost reporting (when connected to the analytics stack).
- **Theme & Accent Customization:** Light/dark/system mode with selectable accent colors (`indigo`, `blue`, `emerald`, `coral`).
- **Multi-User Auth (Optional):** Built-in Better Auth integration (`/api/auth/*`) supporting Google OAuth and email/password sign-in.
- **Preview-Friendly Startup:** Renders the full UI cleanly even before a backend URL is configured; connect to a live backend anytime via environment variables or the **Settings** dialog.

## Tech Stack
- **Framework:** Next.js 16 (App Router, Turbopack, standalone output)
- **Language:** TypeScript 6, React 19
- **Styling:** Tailwind CSS v4, Radix UI, `lucide-react`
- **Agent Streaming:** `@langchain/react`, `@langchain/langgraph-sdk`, `@langchain/core`
- **Visualization & Docs:** `plotly.js`, `react-plotly.js`, `react-markdown`, `mammoth`, `@a2ui/react`
- **Auth:** `better-auth` (JWT + JWKS)
- **Testing:** Vitest, Testing Library, jsdom

## Getting Started

### Prerequisites
- Node.js 24+
- `pnpm` 10+

### Install & Run Locally
```bash
pnpm install
pnpm dev
```
Open `http://localhost:3000`.

### Environment Variables
Configure these in `.env.local` (or in Vercel / your hosting provider):

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_LANGGRAPH_DEPLOYMENT_URL` | For live AI runs | Base URL of the Hiring Brid backend (e.g., `http://127.0.0.1:8129` or `https://api.example.com`) |
| `NEXT_PUBLIC_LANGGRAPH_ASSISTANT_ID` | For live AI runs | Default graph ID (`career_agent`) |
| `NEXT_PUBLIC_LANGSMITH_API_KEY` | Optional | LangSmith API key (leave empty if unused) |
| `NEXT_PUBLIC_AUTH_ENABLED` | Optional | `true` to enable multi-user login (default `false`) |
| `NEXT_PUBLIC_AUTH_GOOGLE_ENABLED` | Optional | `true` to show Google sign-in button |
| `NEXT_PUBLIC_AUTH_EMAIL_PASSWORD_ENABLED` | Optional | `true` to show email/password form |
| `NEXT_PUBLIC_MODEL_OVERRIDE_ENABLED` | Optional | `false` to hide per-run model fields in Settings |
| `NEXT_PUBLIC_CONNECTION_SETTINGS_ENABLED` | Optional | `false` to lock connection fields to build-time env vars |
| `BETTER_AUTH_SECRET` | When auth is on | Secret used to sign auth sessions/tokens |
| `BETTER_AUTH_URL` | When auth is on | Public URL of this frontend |
| `AUTH_DATABASE_URL` | When auth is on | PostgreSQL connection string for Better Auth tables |
| `GOOGLE_AUTH_CLIENT_ID` / `GOOGLE_AUTH_CLIENT_SECRET` | Optional | Google OAuth credentials |

## Scripts
```bash
pnpm dev          # Start dev server (Turbopack)
pnpm build        # Production build (standalone)
pnpm start        # Start production server
pnpm lint         # Run ESLint
pnpm type-check   # Run TypeScript check
pnpm test         # Run Vitest unit & component tests
```

## Project Structure
```text
src/
├── app/
│   ├── api/auth/[...all]/  # Better Auth catch-all route handler
│   ├── components/         # Chat, Workspace, TopBar, ConfigDialog, Charts, A2UI
│   ├── config/             # Agent metadata and file-source mapping
│   ├── hooks/              # Streaming chat, files, threads, quotas, availability
│   ├── lib/                # Artifact API client, file helpers, chart/docx parsers
│   ├── login/              # Multi-user sign-in / sign-up page
│   ├── print/file/         # Print-to-PDF preview route
│   └── page.tsx            # Main split-pane app entry
├── components/ui/          # Radix-based UI primitives
├── lib/                    # Runtime config and auth token utilities
└── providers/              # Client, Chat, FilePreview, Theme, Accent providers
```

## Deployment (Vercel)
1. Import the repository into Vercel.
2. Keep the default Next.js build settings (`pnpm build`).
3. Add `NEXT_PUBLIC_LANGGRAPH_DEPLOYMENT_URL` and `NEXT_PUBLIC_LANGGRAPH_ASSISTANT_ID=career_agent` once the backend is deployed.
