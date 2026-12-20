# Syntrace-web
The visual layer: chat, search, and an interactive map of how modules connect.

## 1. Purpose
 
Text answers explain code well, but "how do these modules connect?" is naturally visual. The web app gives developers:
- A chat to ask questions with clickable citations.
- A search page with filters.
- An interactive graph of modules and symbols.
- A symbol page with source, callers, callees, and impact.
 
It contains **no retrieval logic**. It talks only to `syntrace-api`.
 
**Ships as:** a Next.js app (deployable to Vercel or Docker).
 
## 2. Architecture
 
```mermaid
flowchart LR
    U[Browser] --> N[Next.js app]
    subgraph syntrace-web
        N --> PG[Pages<br/>repos, chat, search, graph, symbol]
        PG --> ST[State + data fetching<br/>TanStack Query]
        ST --> CL[Generated API client<br/>from OpenAPI]
        PG --> UI[UI kit<br/>Tailwind + shadcn/ui]
        PG --> GV[Graph view<br/>React Flow]
        PG --> CV[Code viewer<br/>Shiki or Monaco read-only]
    end
    CL -->|HTTPS + SSE| API[syntrace-api]
```
 
## 3. Page map
 
```mermaid
flowchart TD
    H[Home / repo list] --> RP[Repo overview<br/>index status, stats]
    RP --> CHAT[Chat]
    RP --> SRCH[Search]
    RP --> GR[Module graph]
    CHAT -->|click citation| FV[File viewer<br/>highlighted lines]
    SRCH -->|click result| FV
    GR -->|click node| SYM[Symbol page<br/>source, callers, callees, impact]
    FV --> SYM
    SYM -->|view in graph| GR
```
 
## 4. Key screens
 
| Screen | Contents |
|---|---|
| **Repo list** | Registered repos, index status, add repo form |
| **Repo overview** | Last indexed commit, file/symbol counts, quick actions |
| **Chat** | Streaming answer, citations as chips that open the file at the right lines |
| **Search** | Query box, filters (language, kind, path), result cards with snippets |
| **Graph** | Module-level graph first; double-click to expand into symbols; highlight a path between two nodes |
| **Symbol page** | Signature, docstring, source, callers, callees, "what breaks if I change this" |
 
## 5. Phases
 
### W1: App shell and repo connection → ships in R3
- Next.js + TypeScript + Tailwind, ESLint, CI.
- Generate typed API client from the OpenAPI spec (script in the repo).
- Pages: repo list, add repo, repo overview with live index job progress.
- Environment config for API URL and key.
 
**Done when:** you can register a repo in the browser and watch it index.
 
### W2: Chat with citations → ships in R3
- Chat UI consuming SSE streaming.
- Citations rendered as chips; click opens a read-only file viewer scrolled to and highlighting the cited lines.
- Conversation history in local state (server-side history can wait).
- Loading, error, and "not found" states.
 
**Done when:** asking a question streams an answer and every citation opens the right lines.
 
### W3: Search page → ships in R4
- Search box with debounce, filter controls, result cards.
- Syntax-highlighted snippets, keyboard navigation.
- Shareable URLs (query and filters in the URL).
 
### W4: Module graph → ships in R4
- Module-level graph with React Flow: nodes are modules/folders, edges are import/call aggregates.
- Click a node to see its symbols; expand or collapse levels.
- Layout algorithm (dagre or ELK), zoom, pan, minimap.
- Cap rendered nodes and cluster the rest so big repos stay usable.
 
**Done when:** a medium repo renders in under a few seconds and the structure is understandable at a glance.
 
### W5: Symbol drill-down and impact view → ships in R4
- Symbol page with source, callers, callees.
- "Highlight impact" mode: select a symbol and light up everything that depends on it.
- "Trace path" mode: pick two symbols and highlight the connection.
- Link between graph, symbol page, and chat ("ask about this symbol").
 
### W6: Accounts, polish, multi-repo → ships in R5
- Sign-in, per-user repos, API keys handled server-side (never in the browser bundle).
- Saved conversations, share links for answers.
- Dark mode, responsive layout, accessibility pass, empty states.
- Deployment guide and a live demo repo for visitors.
 
## 6. Tech choices
 
| Concern | Choice |
|---|---|
| Framework | Next.js (App Router) + TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Data | TanStack Query + generated OpenAPI client |
| Graph | React Flow with dagre/ELK layout |
| Code display | Shiki (static highlight) or Monaco (read-only) |
| Streaming | `fetch` + SSE reader |
| Tests | Vitest + Playwright for key flows |
 
## 7. Risks
 
| Risk | Mitigation |
|---|---|
| Huge graphs become unreadable and slow | Module-level default, lazy expansion, node caps, clustering |
| API key exposure | Call the API from server routes; keep keys server-side |
| API changes break the UI | Generated client plus contract tests in `syntrace-api` |
| Time sink on polish | Ship W1 and W2 plain; invest in the graph (W4) because it is the differentiator |
