# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language via a chat interface; Claude generates React components that render live in a sandboxed iframe. Supports authenticated users (persistent projects) and anonymous use.

## Commands

```bash
npm run setup        # First-time: install deps + prisma generate + migrate DB
npm run dev          # Dev server at http://localhost:3000 (Turbopack)
npm run build        # Production build
npm run lint         # ESLint via Next.js
npm run test         # Vitest
npm run db:reset     # Reset SQLite database
```

To run a single test file:
```bash
npx vitest run src/path/to/file.test.ts
```

Environment: add `ANTHROPIC_API_KEY` to `.env`. Without it, a `MockLanguageModel` is used that returns static example code.

## Architecture

### Request flow
1. User types in chat → `ChatProvider` (`lib/contexts/chat-context.tsx`) calls `/api/chat`
2. `/api/chat/route.ts` streams a response using Vercel AI SDK + Claude (or mock), with two tools:
   - `str_replace_editor` — create/edit files (create, str_replace, insert modes)
   - `file_manager` — rename/delete files
3. Tool calls are routed back to `FileSystemContext` (`lib/contexts/file-system-context.tsx`) which updates the in-memory `VirtualFileSystem`
4. `PreviewFrame` (`components/preview/`) detects file changes, transpiles JSX via Babel standalone, injects an ESM import map (React from esm.sh CDN), and sets the iframe's `srcdoc`

### State: two stacked context providers
`FileSystemProvider` wraps `ChatProvider` in `main-content.tsx`. File system state lives in `FileSystemContext`; chat state (messages, input, submit) lives in `ChatContext`.

### Virtual file system
`lib/file-system.ts` — all files are in-memory (a `Map<path, FileNode>`). There is no disk I/O. Files are serialized to JSON and persisted to SQLite via Prisma when a user is authenticated. The root is `/`; entry point must be `/App.jsx`.

### AI provider
`lib/provider.ts` — returns `anthropic('claude-haiku-4-5')` when `ANTHROPIC_API_KEY` is set, otherwise a `MockLanguageModel` that simulates multi-step tool calls with static code.

### System prompt
`lib/prompts/generation.tsx` — instructs Claude to:
- Use `/App.jsx` as the entry point
- Use Tailwind CSS only (no inline styles)
- Use `@/` import aliases for local files
- Keep responses brief; no explanations unless asked

### Auth
JWT sessions in HttpOnly cookies (`lib/auth.ts`). Server Actions in `actions/` handle sign-up/in/out. Middleware (`middleware.ts`) protects `/[projectId]` routes.

### Database
Prisma + SQLite (`prisma/dev.db`). Two models: `User` and `Project`. Projects store `messages` and `data` (file system) as JSON strings.

### Preview rendering
`PreviewFrame` builds a full HTML document string with an ESM import map pointing React/ReactDOM to esm.sh, transpiles all `.jsx`/`.tsx` files with Babel standalone, then sets it as `iframe.srcdoc`. No server-side rendering of the component.

## Code style

- Use comments sparingly — only where logic isn't self-evident.

## Key file locations

| Concern | Path |
|---|---|
| AI streaming endpoint | `src/app/api/chat/route.ts` |
| AI tools (str_replace, file_manager) | `src/lib/tools/` |
| Virtual file system | `src/lib/file-system.ts` |
| File system context + tool handlers | `src/lib/contexts/file-system-context.tsx` |
| Chat context (Vercel AI SDK) | `src/lib/contexts/chat-context.tsx` |
| Preview iframe renderer | `src/components/preview/` |
| JSX → JS transpilation | `src/lib/transform/jsx-transformer.ts` |
| System prompt | `src/lib/prompts/generation.tsx` |
| Auth (JWT) | `src/lib/auth.ts` |
| Server actions | `src/actions/` |
| DB schema | `prisma/schema.prisma` |
