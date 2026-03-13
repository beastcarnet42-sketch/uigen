# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Run all tests
npm run test

# Run a single test file
npx vitest run src/lib/transform/__tests__/jsx-transformer.test.ts

# Production build
npm run build

# Reset database
npm run db:reset
```

## Environment

Copy `.env` and optionally set `ANTHROPIC_API_KEY`. Without it, the app falls back to a `MockLanguageModel` that generates demo components (Counter, ContactForm, Card). With an API key, it uses `claude-haiku-4-5`.

## Architecture

UIGen is a Next.js 15 (App Router) app where users describe React components in natural language, and Claude generates/modifies them in real time with live preview.

### Core Data Flow

1. User sends a message via `ChatInterface` → `chat-context.tsx` (uses Vercel AI SDK's `useAIChat()`)
2. Request hits `src/app/api/chat/route.ts` → calls Claude via `streamText()` with two tools:
   - `str_replace_editor` — view/create/edit files (str_replace, insert, view commands)
   - `file_manager` — rename/delete files
3. Claude's tool calls stream back to the client and are handled in `file-system-context.tsx`
4. `FileSystemContext` updates the in-memory `VirtualFileSystem` (`src/lib/file-system.ts`)
5. `PreviewFrame` detects the entry point (`/App.jsx` is required), transforms JSX via Babel standalone, and renders in a sandboxed iframe with an import map

### Virtual File System

All generated code lives in memory (`VirtualFileSystem` class in `src/lib/file-system.ts`). No disk writes. For authenticated users, the VFS is serialized to JSON and persisted in the `Project.data` column (SQLite via Prisma). The AI system prompt (in `src/lib/prompts/generation.tsx`) instructs Claude to always maintain `/App.jsx` as the root component and use the `@/` import alias.

### State Management

Two React contexts handle global state:
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — messages, input, AI SDK integration, anonymous session tracking
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — VFS state, tool call dispatch, selected file, refresh triggers

### Authentication

JWT-based auth via `jose` library (`src/lib/auth.ts`). 7-day sessions in HttpOnly cookies. Passwords hashed with bcrypt. Server actions in `src/actions/` handle sign-up/sign-in. Middleware (`src/middleware.ts`) protects routes.

### Database

Prisma + SQLite. Schema in `prisma/schema.prisma`. Two models:
- `User` — id, email, password
- `Project` — id, name, userId, messages (JSON), data (JSON for VFS)

Prisma client generated to `src/generated/prisma/`.

### JSX Preview Pipeline

`src/lib/transform/jsx-transformer.ts` uses `@babel/standalone` to transform JSX/TSX at runtime, creates blob URLs, and injects them into the iframe with an import map (React from esm.sh, etc.). CSS files are also handled.

### UI Structure

- `src/app/main-content.tsx` — root layout: resizable left panel (chat) + right panel (Preview/Code tabs)
- `src/components/preview/PreviewFrame.tsx` — iframe-based live preview
- `src/components/editor/CodeEditor.tsx` — Monaco editor
- `src/components/editor/FileTree.tsx` — virtual file browser
- `src/components/ui/` — shadcn/ui components (New York style, Tailwind CSS v4)
