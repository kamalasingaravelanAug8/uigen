# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates them in real-time using a virtual file system (no disk writes). The app supports both authenticated users (with Prisma persistence) and anonymous access.

## Commands

```bash
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run lint         # ESLint validation
npm run test         # Run Vitest unit tests
npm run setup        # Install deps + Prisma client + migrations
npm run db:reset     # Force-reset SQLite database (destructive)
```

Run a single test file:
```bash
npx vitest run src/path/to/__tests__/file.test.tsx
```

## Environment

Copy `.env` and add your key to enable the real AI model:
```
ANTHROPIC_API_KEY=sk-ant-...
```

Without the key, the app falls back to a `MockLanguageModel` that returns static snippets. Both implement `LanguageModelV1` — see `src/lib/provider.ts`.

## Architecture

### Data Flow: Component Generation

```
User message → useChat() (Vercel AI SDK) → POST /api/chat/route.ts
  → streamText() with Claude Haiku (prompt-cached system message)
  → AI calls tools: str_replace_editor | file_manager
  → VirtualFileSystem (in-memory Map) updated
  → FileSystemContext notifies subscribers
  → PreviewFrame: Babel transforms JSX → import map → iframe with SES sandbox
  → onFinish: saves messages + VirtualFileSystem to Prisma (if authenticated)
```

### Key Subsystems

**Virtual File System** (`src/lib/file-system.ts`)  
All generated code lives in an in-memory `Map`. No disk I/O. `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) exposes `getAllFiles()`, `handleToolCall()`, and a `refreshTrigger` for downstream subscribers.

**AI Tools** (`src/app/api/chat/route.ts`)  
Two Zod-validated tools the model uses to edit files:
- `str_replace_editor` — view, create, str_replace, insert, undo_edit
- `file_manager` — rename, delete (supports recursive folder creation)

**Babel Transform Pipeline** (`src/lib/transform/jsx-transformer.ts`)  
Client-side JSX → CommonJS via `@babel/standalone`. Extracts imports, builds an import map resolving `@/` paths, then injects into a sandboxed iframe via `createPreviewHTML()`.

**Auth** (`src/lib/auth.ts`, `src/middleware.ts`)  
JWT in an httpOnly cookie (7-day expiry). `bcrypt` for password hashing. `server-only` import guard prevents auth code from leaking to the client. Server actions in `src/actions/`.

**Database** (`prisma/schema.prisma`)  
SQLite via Prisma. Two models: `User` and `Project`. Projects store `messages` (chat history) and `data` (serialized VirtualFileSystem) as JSON strings.

### State Management

| Context | File | Provides |
|---------|------|---------|
| FileSystemContext | `src/lib/contexts/file-system-context.tsx` | VirtualFileSystem instance, tool call handler |
| ChatContext | `src/lib/contexts/chat-context.tsx` | Vercel AI `useChat()` wrapper, passes files to API body |

### Layout

`src/app/main-content.tsx` renders a three-panel layout (Chat | Preview | Code editor) using `react-resizable-panels`. It wraps both contexts and is used by both the home page (anonymous) and `src/app/[projectId]/page.tsx` (authenticated).

## Tech Stack

- **Framework**: Next.js 15 App Router, React 19, TypeScript 5
- **AI**: `@ai-sdk/anthropic` + Vercel AI SDK (`ai`), model `claude-haiku-4-5`
- **Styling**: Tailwind CSS v4, Radix UI primitives, shadcn/ui (style: new-york)
- **Editor**: Monaco Editor (`@monaco-editor/react`)
- **ORM**: Prisma 6 + SQLite
- **Testing**: Vitest + jsdom + React Testing Library
- **Icons**: Lucide React

## Prompt Caching

The system prompt in `src/app/api/chat/route.ts` uses Anthropic ephemeral cache (`experimental_providerMetadata: { anthropic: { cacheControl: { type: 'ephemeral' } } }`) on the system message to reduce token costs on repeated requests.
