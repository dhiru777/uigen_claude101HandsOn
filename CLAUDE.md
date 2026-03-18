# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in a chat interface, Claude generates the code via tool use, and a sandboxed iframe renders the result in real-time. The app works without an API key (using a mock provider that returns static components).

## Commands

- `npm run setup` — Install deps, generate Prisma client, run migrations (first-time setup)
- `npm run dev` — Start dev server with Turbopack (requires `--require ./node-compat.cjs`)
- `npm run build` — Production build
- `npm run lint` — ESLint
- `npm run test` — Run all tests with Vitest
- `npx vitest run src/path/to/test.ts` — Run a single test file
- `npx prisma migrate dev` — Apply database migrations
- `npm run db:reset` — Reset the SQLite database

## Architecture

### AI Chat Flow
1. **ChatContext** (`src/lib/contexts/chat-context.tsx`) wraps `@ai-sdk/react`'s `useChat` hook, calling `POST /api/chat`
2. **API route** (`src/app/api/chat/route.ts`) uses Vercel AI SDK's `streamText` with two custom tools:
   - `str_replace_editor` — create files, string-replace, insert lines (defined in `src/lib/tools/str-replace.ts`)
   - `file_manager` — rename, delete files (defined in `src/lib/tools/file-manager.ts`)
3. **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`) receives tool calls client-side and applies them to a `VirtualFileSystem` instance

### Virtual File System
`src/lib/file-system.ts` — In-memory file tree (no disk I/O). Used both server-side (in the API route to give the AI tools to manipulate files) and client-side (to track generated code). Serialized as JSON for persistence and transport.

### Live Preview Pipeline
`src/lib/transform/jsx-transformer.ts` transforms generated JSX/TSX using `@babel/standalone`, creates blob URLs, builds an import map (with esm.sh for third-party packages), and produces a self-contained HTML document. `PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) renders this in a sandboxed iframe.

### LLM Provider
`src/lib/provider.ts` — Returns either the real Anthropic model (`claude-haiku-4-5`) or a `MockLanguageModel` if `ANTHROPIC_API_KEY` is not set. The mock simulates multi-step tool calling with counter/form/card components.

### Auth & Data
- JWT-based auth using `jose` (`src/lib/auth.ts`), with bcrypt passwords
- Prisma + SQLite with two models: `User` and `Project` (schema in `prisma/schema.prisma`)
- Prisma client output is at `src/generated/prisma`
- Anonymous users can generate components but data is not persisted server-side

### Routing
- `/` — Anonymous workspace or redirect to most recent project for authenticated users
- `/[projectId]` — Project workspace (authenticated users)

## Tech Choices

- Next.js 15 App Router with Turbopack
- React 19
- Tailwind CSS v4 (PostCSS-based, not the older config-file approach)
- shadcn/ui components in `src/components/ui/` (configured via `components.json`)
- Vitest + jsdom + React Testing Library for tests
- `node-compat.cjs` polyfills required for Next.js compatibility
