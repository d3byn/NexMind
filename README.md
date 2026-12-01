# 🧠 NexMind
 
**An AI-powered productivity workspace.** Notes, kanban boards, a calendar, whiteboards, shared documents and an AI assistant, all in one Next.js app.
 
Most productivity setups end up split across three or four tools. NexMind puts the common pieces in one place and adds Gemini-powered helpers that are deliberately narrow: the assistant can *propose* an action (create a board, add a task, draft a note) but **never writes anything until you confirm it**.
 
![NexMind dashboard](public/dashboard-preview.png)
 
---
 
## Table of contents
 
- [Features](#features)
- [Architecture](#architecture)
  - [System overview](#system-overview)
  - [How a request flows](#how-a-request-flows)
  - [Authentication and user sync](#authentication-and-user-sync)
  - [AI Assistant: propose, then confirm](#ai-assistant-propose-then-confirm)
  - [Real-time collaboration](#real-time-collaboration)
  - [Free plan limits](#free-plan-limits)
- [Data model](#data-model)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Database commands](#database-commands)
- [Project structure](#project-structure)
- [Scripts](#scripts)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [License](#license)
---
 
## Features
 
| Module | What you can do |
|---|---|
| **📝 Notes** | Rich-text editor (Tiptap) with slash commands, word counts, pinning, categories, duplicate, and a trash with restore. Select text and **refine it with AI** (rewrite, shorten, change tone). |
| **🗂️ Boards (Kanban)** | Custom columns, priorities, due dates, colored labels and drag-to-reorder. **Share a board by email**; shared boards get **live presence and comments** through Liveblocks. |
| **📅 Calendar** | Tasks and reminders with all-day support and categories. Unscheduled items wait in a **draft area** until you drop them on a date. Board tasks can **sync into the calendar**. |
| **🎨 Whiteboard** | Excalidraw canvas with scenes saved per user. **Describe a diagram in words** and Gemini generates a first version of the scene. |
| **📚 Spaces and Pages** | Longer documents grouped into spaces, with favourites, archiving, duplicating, comments, email sharing, AI text refine, and **links between a page and kanban tasks**. |
| **🤖 AI Assistant** | A chat panel that reads a snapshot of your workspace and proposes one of **nine action types**. Every proposal needs your explicit confirmation before it runs. |
| **🧩 AI Template Builder** | Describe a small tool in plain English and Gemini generates a working app definition. Use it, keep its state, and optionally pin it to the sidebar. |
| **📊 Dashboard** | Overview of feature status, quick actions, upcoming items, recent pages and recent activity. |
| **⚙️ Settings** | Theme (light, dark, system), default calendar view, default task priority, auto-save, privacy mode, notification preferences, custom categories, per-feature AI toggles and a **data export**. |
| **💳 Plan limits** | Free accounts are capped (see [Free plan limits](#free-plan-limits)). Clerk billing plans lift the caps. |
 
### The nine assistant actions
 
`create_kanban_board` · `create_kanban_task` · `create_calendar_item` · `create_note` · `update_note_content` · `create_whiteboard` · `generate_whiteboard_diagram` · `generate_template_app` · `update_settings`
 
---
 
## Architecture
 
### System overview
 
```mermaid
flowchart LR
    subgraph Browser["Browser"]
        UI["React 19 UI<br/>Tiptap, Excalidraw, Liveblocks UI"]
    end
 
    subgraph Next["Next.js 16 app, App Router"]
        MW["proxy.ts<br/>Clerk middleware"]
        PAGES["Server components<br/>page.tsx per feature"]
        ACTIONS["Server actions<br/>actions.ts per feature"]
        LBAPI["API routes<br/>/api/liveblocks-auth<br/>/api/liveblocks-users"]
        LIB["lib/<br/>plan limits, user sync, helpers"]
    end
 
    subgraph Services["External services"]
        CLERK["Clerk<br/>auth + billing plans"]
        NEON[("Neon Postgres<br/>via Drizzle ORM")]
        GEMINI["Google Gemini<br/>@google/genai"]
        LB["Liveblocks<br/>presence + comments"]
    end
 
    UI -->|"navigation"| MW
    MW -->|"verify session"| CLERK
    MW --> PAGES
    UI -->|"call server actions"| ACTIONS
    PAGES --> ACTIONS
    ACTIONS --> LIB
    ACTIONS -->|"read and write"| NEON
    ACTIONS -->|"prompts"| GEMINI
    UI -->|"request room token"| LBAPI
    LBAPI -->|"check board access"| NEON
    LBAPI -->|"authorize session"| LB
    UI <-->|"live sync"| LB
```
 
**Key idea:** almost all data access goes through **server actions**. There are only two API routes, and both exist for Liveblocks authentication.
 
### How a request flows
 
Every feature folder follows the same three-file shape:
 
```mermaid
flowchart LR
    A["page.tsx<br/>route + initial data"] --> B["*-workspace.tsx<br/>client component UI"]
    B -->|"user action"| C["actions.ts<br/>server actions"]
    C --> D["getCurrentDatabaseUser()"]
    D --> E["Check limits and settings"]
    E --> F[("Drizzle query<br/>scoped to user id")]
    F --> C
    C -->|"typed result"| B
```
 
Each action first resolves the signed-in user, then checks plan limits or feature toggles where needed, and only then reads or writes data scoped to that user's internal id.
 
### Authentication and user sync
 
Clerk handles sign-in and billing plans. NexMind mirrors each Clerk user into its own `users` table, so every other table keys off an **internal integer id** instead of the Clerk id.
 
```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant C as Clerk
    participant A as Server action
    participant DB as Neon Postgres
 
    U->>C: Sign in or sign up
    C-->>U: Session
    U->>A: Any request
    A->>C: currentUser()
    C-->>A: Clerk id + email + name
    A->>DB: Find user by clerk_id
    alt Row exists and is up to date
        DB-->>A: Internal user id
    else New or changed
        A->>DB: Insert or update (on conflict clerk_id)
        DB-->>A: Internal user id
    end
    A->>A: Continue with the internal id
```
 
The lookup is wrapped in React's `cache()`, so it runs only once per request even if several actions need the user.
 
### AI Assistant: propose, then confirm
 
The assistant never writes on its own. It returns a **proposal**, and the UI only executes it after you click confirm.
 
```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as Assistant UI
    participant S as sendAssistantMessage
    participant G as Gemini
    participant X as executeAssistantAction
    participant DB as Neon Postgres
 
    U->>UI: "Add a task to my launch board for Friday"
    UI->>S: Last 12 messages
    S->>S: Check AI is enabled + count the daily AI action
    S->>DB: Build workspace snapshot (boards, notes, calendar...)
    S->>G: Instructions + snapshot + conversation
    G-->>S: Strict JSON (text, optional action)
    S->>S: Validate and clean the proposal
    S-->>UI: Message + proposed action (requiresConfirmation: true)
    UI-->>U: Show the proposal card
    U->>UI: Confirm
    UI->>X: Execute the action
    X->>DB: Create board, task, note, etc.
    X-->>UI: Result message + link
```
 
Safeguards:
 
- The model must return **strict JSON**; the response is parsed and every field is sanitized.
- Only the **nine whitelisted action types** are accepted. Anything else is dropped.
- If required details are missing, the assistant is told to **ask a clarification question** instead of proposing a save.
- Calendar writes require a valid `YYYY-MM-DD` date, and times must be `HH:mm`.
- Each assistant call counts toward the daily AI limit on the free plan.
### Real-time collaboration
 
Shared kanban boards use Liveblocks for presence and comments. Access is checked on the server before a room token is issued.
 
```mermaid
flowchart TD
    A["Open a shared board"] --> B["POST /api/liveblocks-auth<br/>room = kanban-board:ID"]
    B --> C{"Signed in with Clerk?"}
    C -->|"no"| X1["401 Unauthorized"]
    C -->|"yes"| D["Upsert the user and accept pending invites for their email"]
    D --> E{"Owns the board<br/>or has an editor share?"}
    E -->|"no"| X2["403 Forbidden"]
    E -->|"yes"| F["Create a Liveblocks session<br/>with name, color, initials"]
    F --> G["Return the token"]
    G --> H["Live presence + task comments"]
```
 
Sharing works by email: the owner invites an address, and the invite is accepted automatically the first time that person opens the board.
 
### Free plan limits
 
```mermaid
flowchart TD
    A["Create board, task, note, space or whiteboard"] --> B{"Pro plan on Clerk?"}
    B -->|"yes"| OK["Allowed, unlimited"]
    B -->|"no"| C["Count existing items for this user"]
    C --> D{"Under the free limit?"}
    D -->|"yes"| OK2["Allowed"]
    D -->|"no"| ERR["Error: free plan limit reached, upgrade to Pro"]
```
 
| Resource | Free limit |
|---|---|
| Boards | 3 |
| Tasks | 25 |
| Notes | 10 |
| Spaces | 2 |
| Whiteboards | 2 |
| AI actions per day | 50 |
 
AI usage is tracked in a `user_ai_usage` table with one row per user per day, incremented atomically with `ON CONFLICT DO UPDATE`.
 
---
 
## Data model
 
Tables are defined in [`db/schema.ts`](db/schema.ts). Everything keys off `users.id`, and child rows are removed automatically when their parent is deleted (`ON DELETE CASCADE`).
 
```mermaid
erDiagram
    USERS ||--o{ CALENDAR_ITEMS : owns
    USERS ||--o{ KANBAN_BOARDS : owns
    USERS ||--o{ NOTES : owns
    USERS ||--o{ WHITEBOARDS : owns
    USERS ||--o{ GENERATED_APPS : owns
    USERS ||--o{ SPACES : owns
    USERS ||--|| USER_SETTINGS : has
    USERS ||--o{ USER_CATEGORIES : defines
    USERS ||--o{ USER_AI_USAGE : "tracked daily"
 
    KANBAN_BOARDS ||--o{ KANBAN_COLUMNS : contains
    KANBAN_COLUMNS ||--o{ KANBAN_TASKS : contains
    KANBAN_BOARDS ||--o{ KANBAN_BOARD_SHARES : "shared via"
    KANBAN_TASKS }o--o| CALENDAR_ITEMS : "syncs to"
 
    SPACES ||--o{ SPACE_PAGES : contains
    SPACES ||--o{ SPACE_SHARES : "shared via"
    SPACE_PAGES ||--o{ PAGE_COMMENTS : has
    SPACE_PAGES ||--o{ PAGE_TASK_LINKS : links
    KANBAN_TASKS ||--o{ PAGE_TASK_LINKS : "linked from"
```
 
| Group | Tables |
|---|---|
| Identity | `users` (mirrors Clerk users) |
| Planning | `calendar_items`, `kanban_boards`, `kanban_columns`, `kanban_tasks`, `kanban_board_shares` |
| Writing | `notes`, `spaces`, `space_pages`, `space_shares`, `page_comments`, `page_task_links` |
| Visual | `whiteboards` |
| AI | `generated_apps`, `user_ai_usage` |
| Preferences | `user_settings`, `user_categories` |
 
---
 
## Tech stack
 
| Layer | Technology |
|---|---|
| Framework | **Next.js 16** (App Router), **React 19** |
| Language | **TypeScript** |
| Styling | **Tailwind CSS v4**, shadcn-style components, Lucide icons |
| Database | **Neon** serverless Postgres, **Drizzle ORM** |
| Auth and billing | **Clerk** |
| AI | **Google Gemini** via `@google/genai` |
| Real-time | **Liveblocks** (presence and comments) |
| Editors | **Tiptap** (notes and pages), **Excalidraw** (whiteboard) |
 
---
 
## Getting started
 
### Prerequisites
 
- **Node.js 20+**
- Free accounts for:
  - [Neon](https://neon.tech): Postgres database
  - [Clerk](https://clerk.com): authentication
  - [Liveblocks](https://liveblocks.io): presence and comments
  - [Google AI Studio](https://aistudio.google.com): Gemini API key
### Installation
 
```bash
# 1. Clone and install
git clone https://github.com/d3byn/NexMind.git
cd NexMind
npm install
 
# 2. Create your env file
cp .env.example .env
# fill in the values (see the table below)
 
# 3. Create the database tables
npm run db:push
 
# 4. Start the dev server
npm run dev
```
 
Open **http://localhost:3000**, create an account and you land in the workspace.
 
### Production build
 
```bash
npm run build
npm run start
```
 
---
 
## Environment variables
 
Copy `.env.example` to `.env` and fill in these values.
 
| Variable | Required | Where to get it / what it does |
|---|---|---|
| `NEXT_PUBLIC_APP_URL` | yes | Base URL. `http://localhost:3000` in development |
| `DATABASE_URL` | yes | Neon dashboard, **Connection string** (pooled) |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | yes | Clerk dashboard, API keys |
| `CLERK_SECRET_KEY` | yes | Clerk dashboard, API keys |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | yes | `/sign-in` |
| `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | yes | `/sign-up` |
| `LIVEBLOCKS_SECRET_KEY` | yes | Liveblocks dashboard. Needed for shared-board presence and comments |
| `GEMINI_API_KEY` | yes | Google AI Studio. Powers every AI feature |
 
> 🔒 **Never commit `.env`** and never hard-code a database URL or API key in source files. Only `.env.example` (with empty values) belongs in Git.
 
**Pro plan:** the app treats a Clerk billing plan with the slug `pro` as the unlimited tier. Create a plan with that slug in Clerk if you want to test it.
 
---
 
## Database commands
 
The schema lives in [`db/schema.ts`](db/schema.ts) and generated SQL migrations are in `drizzle/`.
 
```bash
npm run db:generate   # create a migration from schema changes
npm run db:push       # push the schema straight to Neon
npm run db:studio     # browse and edit data in Drizzle Studio
```
 
---
 
## Project structure
 
```text
.
├── app/
│   ├── ai-assistant/          Chat assistant, proposals and execution
│   ├── ai-template-builder/   Prompt-to-app generation
│   ├── calendar/              Calendar board
│   ├── dashboard/             Overview and activity
│   ├── kanban/                Boards, columns, tasks, sharing
│   ├── notes/                 Tiptap notes and AI refine
│   ├── spaces/                Spaces and pages
│   ├── whiteboard/            Excalidraw canvas and diagram generation
│   ├── settings/              Preferences, categories, data export
│   ├── sign-in/, sign-up/     Clerk auth pages
│   └── api/
│       ├── liveblocks-auth/   Room authorization
│       └── liveblocks-users/  User lookup for Liveblocks
├── components/                App shell, landing page, UI primitives
├── db/                        Drizzle schema and client
├── drizzle/                   Generated SQL migrations
├── lib/                       Plan limits, user sync, Liveblocks helpers, theme
├── public/                    Images
├── proxy.ts                   Clerk middleware
└── drizzle.config.ts          Drizzle Kit configuration
```
 
Each feature folder uses the same shape:
 
| File | Role |
|---|---|
| `page.tsx` | The route: loads initial data on the server |
| `actions.ts` | Server actions: all reads, writes and AI calls |
| `*-workspace.tsx` | Client component: the interactive UI |
 
---
 
## Scripts
 
| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run db:generate` | Generate a Drizzle migration |
| `npm run db:push` | Push the schema to the database |
| `npm run db:studio` | Open Drizzle Studio |
 
---
 
 
## License
 
Released under the [MIT License](LICENSE).
 
