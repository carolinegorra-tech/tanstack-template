# CLAUDE.md — AI Assistant Guide for TanStack Chat Template

## Project Overview

This is a **full-stack AI chat application** built with the TanStack ecosystem and integrated with Anthropic's Claude API. It features real-time streaming responses, conversation management, custom system prompts, and optional persistent storage via Convex.

- **Demo**: https://tanstack-starter.netlify.app/
- **License**: MIT
- **Deployment target**: Netlify

---

## Quick Reference Commands

```bash
# Install dependencies
npm install

# Start development server
npm run dev        # or: npm start

# Production build
npm run build

# Preview production build
npm run serve
```

There is **no test runner or linter configured** in this project. No `npm test`, `eslint`, or `prettier` scripts exist.

---

## Tech Stack

| Layer            | Technology                                  |
| ---------------- | ------------------------------------------- |
| Framework        | TanStack Start (1.114.x) + React 19        |
| Routing          | TanStack Router (file-based, auto-split)    |
| State Management | TanStack Store                              |
| Build Tool       | Vite 6 + Vinxi                              |
| Styling          | Tailwind CSS 4 (utility-first, dark theme)  |
| AI Integration   | Anthropic SDK (`claude-3-5-sonnet-20241022`) |
| Database         | Convex (optional, backend-as-a-service)     |
| Error Monitoring | Sentry (optional)                           |
| Markdown         | react-markdown + rehype plugins             |
| Deployment       | Netlify (server preset)                     |

---

## Project Structure

```
tanstack-template/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ChatMessage.tsx  # Renders AI/user messages with markdown
│   │   ├── ChatInput.tsx    # Auto-expanding text input + send button
│   │   ├── WelcomeScreen.tsx# Landing page for new conversations
│   │   ├── LoadingIndicator.tsx # Animated "Thinking" indicator
│   │   ├── Sidebar.tsx      # Left nav with conversation list
│   │   └── SettingsDialog.tsx # Modal for system prompt management
│   ├── routes/              # TanStack Router file-based routes
│   │   ├── __root.tsx       # Root layout (Convex provider, devtools, meta)
│   │   └── index.tsx        # Main chat page (primary application logic)
│   ├── store/               # TanStack Store state management
│   │   ├── store.ts         # State definition, actions, selectors
│   │   └── hooks.ts         # React hooks (useAppState, useConversations)
│   ├── utils/
│   │   └── ai.ts            # Claude API server function (streaming)
│   ├── api.ts               # API handler configuration
│   ├── client.tsx            # Client-side entry point
│   ├── ssr.tsx              # Server-side rendering entry
│   ├── router.tsx           # Router creation and config
│   ├── convex.tsx           # Convex client provider wrapper
│   ├── sentry.ts            # Sentry error monitoring setup
│   ├── styles.css           # Global styles + Tailwind imports
│   └── routeTree.gen.ts     # AUTO-GENERATED — do not edit
├── convex/                  # Convex backend
│   ├── schema.ts            # Database schema (conversations table)
│   ├── conversations.ts     # CRUD mutations/queries
│   ├── _generated/          # AUTO-GENERATED Convex types — do not edit
│   ├── convex.json          # Convex project config
│   └── tsconfig.json        # Convex-specific TS config
├── public/                  # Static assets
├── app.config.ts            # TanStack Start config (server preset, app dir)
├── vite.config.js           # Vite plugins and build config
├── tsconfig.json            # TypeScript config (strict mode, ES2022)
├── postcss.config.ts        # PostCSS with Tailwind plugin
├── netlify.toml             # Netlify deployment settings
├── renovate.json            # Automated dependency updates
├── .env.example             # Environment variable template
└── package.json             # Dependencies and scripts
```

---

## Environment Variables

```bash
VITE_ANTHROPIC_API_KEY    # Required — Anthropic Claude API key
VITE_CONVEX_URL           # Optional — Convex deployment URL
VITE_SENTRY_DSN           # Optional — Sentry error tracking DSN
SENTRY_AUTH_TOKEN          # Optional — Sentry auth token (build-time only)
```

Copy `.env.example` to `.env` and fill in values. Never commit `.env`.

---

## Architecture & Key Patterns

### File-Based Routing (TanStack Router)

Routes live in `src/routes/`. The file `src/routeTree.gen.ts` is **auto-generated** — never edit it manually. Adding a new route file automatically registers it.

- `__root.tsx` — root layout wrapping all pages
- `index.tsx` — the main (and currently only) chat page

### Server Functions

AI calls are handled via TanStack Start server functions (`createServerFn`) in `src/utils/ai.ts`. This keeps the API key server-side only. The `genAIResponse` function streams Claude responses as a `ReadableStream`.

### Dual-Write State Pattern

The app uses a **local-first, sync-to-cloud** approach:

1. **TanStack Store** (`src/store/store.ts`) holds all local state — conversations, prompts, loading flags.
2. **Convex** (when configured) provides persistent cloud storage.
3. The `useConversations` hook in `src/store/hooks.ts` writes to local state first for instant UI updates, then asynchronously syncs to Convex. If Convex is unavailable, the app degrades gracefully to local-only.

### Streaming Responses

Claude API responses stream token-by-token via native `ReadableStream`. The chat UI appends tokens as they arrive, showing a `LoadingIndicator` during generation.

### Component Conventions

- Components are in `src/components/`, one component per file.
- All components use **functional React with hooks**.
- Styling uses **Tailwind CSS utility classes inline** — no separate CSS modules.
- The app uses a **dark theme** (gray-900 background) with **orange-to-red gradient accents**.

---

## State Management Details

### Store (`src/store/store.ts`)

**State shape:**
```typescript
{
  prompts: Prompt[]                    // Custom system prompts
  conversations: Conversation[]        // All chat conversations
  currentConversationId: string | null // Active conversation ID
  isLoading: boolean                   // AI response in progress
}
```

**Key actions:** `createPrompt`, `deletePrompt`, `setPromptActive`, `addConversation`, `deleteConversation`, `addMessage`, `setLoading`, `updateConversationTitle`

**Key selectors:** `getActivePrompt`, `getPrompts`, `getConversations`, `getCurrentConversation`, `getIsLoading`

### Hooks (`src/store/hooks.ts`)

- `useAppState()` — direct store access for settings/prompts
- `useConversations()` — hybrid hook combining local store + Convex persistence

---

## Convex Backend

### Schema (`convex/schema.ts`)

Single table `conversations` with fields:
- `title: string`
- `messages: Array<{ id: string, role: 'user' | 'assistant', content: string }>`

### API (`convex/conversations.ts`)

- **Queries:** `list()`, `get(id)`
- **Mutations:** `create(title, messages?)`, `updateTitle(id, title)`, `addMessage(conversationId, message)`, `remove(id)`

---

## Coding Conventions

- **Language**: TypeScript with strict mode enabled (`noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`)
- **Target**: ES2022, ESNext modules, bundler module resolution
- **JSX**: React JSX automatic runtime (`react-jsx`)
- **Imports**: Use path aliases via `vite-tsconfig-paths` when available
- **State updates**: Always update local store first, then sync to Convex
- **Error handling in AI calls**: Check for rate limits (429), auth errors (401), and connection issues (503)
- **No barrel exports for components**: Import directly from component files
- **Generated files to never edit**:
  - `src/routeTree.gen.ts`
  - `convex/_generated/*`

---

## Styling Guide

- **Framework**: Tailwind CSS 4 with PostCSS
- **Theme**: Dark mode by default (gray-900, gray-800 backgrounds)
- **Accent colors**: Orange-500 to Red-600 gradients
- **Text colors**: Gray-50 (primary), Gray-300 (secondary)
- **Custom scrollbar**: Orange accent (defined in `src/styles.css`)
- **Prose/markdown styles**: Custom overrides in `src/styles.css` for code blocks, tables, blockquotes, links
- **Animations**: Tailwind built-in (bounce, spin, pulse) for loading states

---

## Deployment

The app deploys to **Netlify** with server-side rendering:

- `app.config.ts` sets `server.preset: 'netlify'`
- `netlify.toml` configures the template environment variable
- Build command: `npm run build` (runs `vinxi build`)
- The Vinxi/Vite build produces both client and server bundles

---

## Key Files for Common Tasks

| Task                        | File(s)                                      |
| --------------------------- | -------------------------------------------- |
| Modify chat UI/logic        | `src/routes/index.tsx`                       |
| Change AI model or behavior | `src/utils/ai.ts`                            |
| Add a new route/page        | Create file in `src/routes/`                 |
| Modify state shape          | `src/store/store.ts`                         |
| Update store React hooks    | `src/store/hooks.ts`                         |
| Edit component appearance   | `src/components/<ComponentName>.tsx`          |
| Change database schema      | `convex/schema.ts`                           |
| Add Convex queries/mutations| `convex/conversations.ts`                    |
| Global styles/markdown CSS  | `src/styles.css`                             |
| Vite plugins/build config   | `vite.config.js`                             |
| App-level config            | `app.config.ts`                              |
| Sentry configuration        | `src/sentry.ts`                              |

---

## Gotchas & Notes

- **No test suite exists** — there are no test files or test scripts configured.
- **No linter/formatter configured** — no ESLint or Prettier config files.
- **Convex is optional** — the app works fully without `VITE_CONVEX_URL`; it falls back to local state only.
- **Sentry is optional** — source maps and error tracking are only enabled if `SENTRY_AUTH_TOKEN` / `VITE_SENTRY_DSN` are set.
- **`routeTree.gen.ts` is auto-generated** by TanStack Router's Vite plugin — never edit it. VSCode settings already exclude it from search.
- **API key security** — `VITE_ANTHROPIC_API_KEY` is used in a server function, so it stays server-side despite the `VITE_` prefix.
- **Renovate** is configured for automated dependency updates via `renovate.json`.
