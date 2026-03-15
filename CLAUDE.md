# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language and get AI-generated code with a real-time preview. The app uses a virtual (in-memory) file system — no generated files are written to disk.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Dev server with Turbopack (NODE_OPTIONS='--require ./node-compat.cjs' is set automatically)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest
npm run db:reset     # Reset SQLite database (--force)
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/<file>.test.ts
```

## Architecture

### Request Flow

1. User sends a message in the chat UI
2. `ChatProvider` (wraps Vercel AI SDK `useChat`) sends it to `/api/chat`
3. The route streams a response using `streamText` with two tools: `str_replace_editor` and `file_manager`
4. Tool calls mutate the virtual file system; results are streamed back
5. On completion, the project is saved to SQLite via Prisma

### Virtual File System (`src/lib/file-system.ts`)

Central to the app. A `Map`-based in-memory FS with full CRUD, directory traversal, and serialization. Never writes to disk.

The frontend serializes the FS state and sends it with each chat request. The API route deserializes it via `deserializeFromNodes()`, runs tool calls against it, then serializes the result back. This round-trip is how state stays in sync — the backend has no persistent in-memory FS between requests.

`FileSystemContext` holds the current `VirtualFileSystem` instance on the frontend and updates it from tool call results streamed from the API.

### AI Tools (`src/lib/tools/`)

- `str_replace_editor` — raw object (not using `tool()` wrapper) that performs `view`, `create`, `str_replace`, `insert`, and `undo_edit` (stub) commands
- `file_manager` — uses `tool()` wrapper; handles `rename` and `delete` commands

Both mutate the shared `fileSystem` instance and return string feedback to the model.

### Preview (`src/components/preview/`, `src/lib/transform/`)

`PreviewFrame.tsx` builds an iframe via `srcdoc`. The JSX transformer (`src/lib/transform/jsx-transformer.ts`) handles:
- Runtime Babel compilation (`@babel/standalone`)
- Import map generation using `esm.sh` CDN for React 19 and blob URLs for user components
- CSS import stripping (CSS imports are removed from compiled code)
- Auto-detection of the entry point — tries `/App.jsx`, `/App.tsx`, `/index.jsx`, `/index.tsx`, `/src/App.jsx`, `/src/App.tsx` in order

### Mock Provider (`src/lib/provider.ts`)

When `ANTHROPIC_API_KEY` is absent or empty, the app uses `MockLanguageModel`, which simulates a 4-step conversation (create component → add styling → create `App.jsx` → summary). It implements the full `LanguageModelV1` interface and streams characters with delays. Detects component type from keywords in the user prompt (form, card, counter).

### Authentication

JWT-based auth via `jose`; passwords hashed with `bcrypt`. Middleware (`src/middleware.ts`) guards `/api/projects` and `/api/filesystem` routes. `JWT_SECRET` defaults to `"development-secret-key"` if unset. Cookie name: `auth-token` (httpOnly, 7-day expiry). Server actions in `src/actions/` handle session checks.

### Database

SQLite via Prisma. Schema: `User` (email, password) → `Project` (name, messages JSON, serialized FS data, userId). Migrations live in `prisma/migrations/`. The Prisma client is generated into `src/generated/prisma/`.

### Key Source Directories

```
src/
├── actions/         # Server actions (auth, project CRUD)
├── app/
│   ├── api/chat/    # Streaming chat endpoint (maxDuration: 120s)
│   ├── [projectId]/ # Dynamic project page (server component → client MainContent)
│   └── auth/        # Login/signup pages
├── components/
│   ├── chat/        # Chat UI
│   ├── editor/      # Monaco code editor
│   ├── preview/     # Live preview iframe
│   └── ui/          # Shadcn UI primitives
├── lib/
│   ├── contexts/    # ChatContext, FileSystemContext
│   ├── prompts/     # System prompts for the AI
│   ├── tools/       # AI tool definitions
│   └── transform/   # JSX compilation and import map generation
└── middleware.ts
```

## Environment

Requires a `.env` file with `ANTHROPIC_API_KEY` (falls back to mock if absent). The dev script automatically injects `NODE_OPTIONS='--require ./node-compat.cjs'`, which deletes non-functional `localStorage`/`sessionStorage` globals that Node.js 25+ exposes by default, preventing SSR breakage in dependencies that check for their existence.
