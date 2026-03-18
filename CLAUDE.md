# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- **Setup**: `npm run setup` (installs deps, generates Prisma client, runs migrations)
- **Dev server**: `npm run dev` (Next.js with Turbopack on port 3000)
- **Dev daemon**: `npm run dev:daemon` (same but backgrounded, logs to `logs.txt`)
- **Build**: `npm run build`
- **Lint**: `npm run lint`
- **Tests**: `npm run test` (vitest with jsdom)
- **Single test**: `npx vitest run path/to/test.ts`
- **DB reset**: `npm run db:reset`
- **Prisma generate**: `npx prisma generate` (after schema changes)
- **Prisma migrate**: `npx prisma migrate dev` (after schema changes)

All `dev`/`build`/`start` scripts require `NODE_OPTIONS='--require ./node-compat.cjs'` — this is already wired into the npm scripts. The compat shim removes `localStorage`/`sessionStorage` globals on the server to fix Node.js 25+ SSR issues.

## Architecture

UIGen is an AI-powered React component generator. Users describe components in a chat, Claude generates them using tool calls, and a live preview renders the result — all without writing files to disk.

### Core Flow

1. **Chat API** (`src/app/api/chat/route.ts`): Receives messages + serialized virtual filesystem, streams responses via Vercel AI SDK (`streamText`). The AI has two tools: `str_replace_editor` (create/edit files) and `file_manager` (rename/delete). Tool implementations are in `src/lib/tools/`.

2. **Virtual File System** (`src/lib/file-system.ts`): In-memory tree of `FileNode` objects. Serialized to/from JSON for transport between client and server. The AI operates on this VFS server-side; tool call results are replayed client-side.

3. **Client-side tool replay** (`src/lib/contexts/file-system-context.tsx`): The `FileSystemProvider` keeps a client-side VFS instance. When the AI makes tool calls, `handleToolCall` applies the same operations to the client VFS, triggering re-renders.

4. **Live preview** (`src/components/preview/PreviewFrame.tsx` + `src/lib/transform/jsx-transformer.ts`): Transforms all VFS files with Babel (JSX → JS), creates blob URLs, builds an import map, and renders in a sandboxed iframe. Third-party imports are resolved via esm.sh. CSS files are injected as `<style>` tags.

### Key Contexts

- **FileSystemProvider**: Wraps the VFS, exposes file CRUD, handles tool call replay
- **ChatProvider** (`src/lib/contexts/chat-context.tsx`): Wraps `useChat` from `@ai-sdk/react`, wires tool calls to the FileSystemProvider

### AI Provider

`src/lib/provider.ts`: If `ANTHROPIC_API_KEY` is set, uses Claude (haiku-4-5). Otherwise, falls back to a `MockLanguageModel` that returns static components — useful for development without an API key.

### Auth & Persistence

- JWT-based auth via `jose` (not NextAuth) — see `src/lib/auth.ts`
- Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem`
- Anonymous users can use the app but can't persist projects
- Prisma with SQLite (`prisma/schema.prisma`): `User` and `Project` models. Projects store serialized messages and VFS data as JSON strings.
- Prisma client is generated to `src/generated/prisma` (non-standard output path)

### UI Components

Uses shadcn/ui (new-york style) with Radix primitives. UI components live in `src/components/ui/`. Add new components via `npx shadcn@latest add <component>`.

### Generation Prompt

`src/lib/prompts/generation.tsx`: Instructs the AI that every project must have a root `/App.jsx` as the entrypoint. Components use Tailwind CSS. File imports use the `@/` alias.

### Path alias

`@/*` maps to `./src/*` in the app codebase (tsconfig paths). Inside the virtual filesystem, `@/` maps to the VFS root `/`.
