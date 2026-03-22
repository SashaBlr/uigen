# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server at localhost:3000 (Turbopack)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all tests with Vitest
npx vitest run path/to/test.ts   # Run a single test file
npm run db:reset     # Reset database (destructive)
```

All scripts use `cross-env NODE_OPTIONS="--require ./node-compat.cjs"` to fix Node 25+ SSR compatibility with Web Storage globals.

## Architecture Overview

UIGen is a Next.js 15 App Router app that uses Claude AI to generate React components with a live preview.

### Core Data Flow

1. User submits a prompt in the chat interface
2. `POST /api/chat` streams a response using Vercel AI SDK's `streamText()`
3. Claude calls tools (`str_replace_editor`, `file_manager`) to create/modify virtual files
4. The FileSystem context applies tool results to an in-memory file tree
5. The PreviewFrame re-renders the virtual `/App.jsx` via Babel JSX transformation in an iframe
6. On completion, the project (messages + file system state) is persisted to SQLite via Prisma

### Key Architectural Pieces

**Provider / Model Selection** (`src/lib/provider.ts`): If `ANTHROPIC_API_KEY` is set, uses `claude-haiku-4-5`. Otherwise, falls back to a `MockLanguageModel` that returns static components. This means the app works without an API key.

**Virtual File System** (`src/lib/file-system.ts`): In-memory tree with full CRUD, text editing (`replaceInFile`, `insertInFile`), and serialization to/from plain objects for database storage. Components are stored at virtual paths like `/App.jsx`, `/components/Button.jsx`.

**Context Providers** (both wrap `src/app/main-content.tsx`):
- `FileSystemProvider`: Holds the VFS instance, handles AI tool calls, triggers re-renders
- `ChatProvider`: Wraps `useAIChat` from `@ai-sdk/react`, sends file system state to the API on each request

**Authentication**: JWT sessions via `jose`, stored in an httpOnly cookie (7-day expiry). `src/lib/auth.ts` handles create/get/delete/verify. Server actions in `src/actions/index.ts` handle sign-up (bcrypt), sign-in, sign-out. Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem` routes.

**Anonymous Work Tracking** (`src/lib/anon-work-tracker.ts`): Unauthenticated users' chat history and VFS state are saved to `sessionStorage`. On sign-in, `src/hooks/use-auth.ts` migrates this work into a new saved project automatically.

**System Prompt** (`src/lib/prompts/generation.tsx`): Uses Anthropic's `cacheControl` for cost optimization. Instructs Claude to always create `/App.jsx` first, use Tailwind CSS, and import other files with the `@/` alias.

### Database (Prisma + SQLite)

The schema is defined in `prisma/schema.prisma` — reference it to understand the structure of data stored in the database.

- `User`: id, email, bcrypt-hashed password
- `Project`: id, name, userId (nullable), `messages` (JSON string of chat history), `data` (JSON string of serialized VFS state)

### Path Alias

`@/*` maps to `./src/*` (configured in `tsconfig.json`).

## Code Style

Use comments sparingly — only for complex logic that isn't self-evident from the code.
