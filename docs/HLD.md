# High-Level Design (HLD): CoWrite

## 1. System Overview
CoWrite follows a **client-server + CRDT real-time synchronization architecture** hosted on a unified Node.js backend that serves both REST APIs and WebSocket upgrades over a single HTTP server (`Server/server.js`).

### Architectural Principles
1. **Single-Port Unified Backend**: Express REST endpoints and the Yjs WebSocket server share the same `http.Server` instance (`Server/server.js`), simplifying deployment, CORS/cookie handling, and authentication.
2. **Conflict-Free Real-Time Sync**: Concurrent document mutations use **Yjs** (Y.Doc CRDTs) synchronized over binary WebSocket frames (`y-websocket`) and persisted incrementally in MongoDB via `y-mongodb-provider`.
3. **Offline-First Client Resilience**: The browser stores local CRDT state in **IndexedDB** (`y-indexeddb`) so edits survive network drops and synchronize automatically on reconnect.
4. **Defense-in-Depth Access Control**: Every REST route (`verifyToken`) and WebSocket `upgrade` handshake (`attachWebSocketServer`) independently authenticates identity (JWT) and authorizes document role (`owner` | `editor` | `viewer`), with real-time binary message inspection blocking writes from viewers.
5. **Hybrid Local + Cloud AI**: Latency-sensitive autocomplete runs locally first (Trie + N-Gram dictionary) before falling back to Groq LLM completions (`/api/ai/predict`), while heavy document edits and Doc Copilot queries use `/api/ai/generate`.

---

## 2. System Architecture Diagram

```mermaid
flowchart TB
    subgraph Browser["Client Browser (React + Vite + TailwindCSS)"]
        UI["Pages (Dashboard, Editor, PublicEditor, Auth)"]
        TipTap["TipTap / ProseMirror Engine"]
        YClient["Yjs Doc + WebsocketProvider"]
        IDB[("IndexedDB (y-indexeddb)")]
        LocalAI["Local Prediction (Trie + N-Gram)"]
        PDF["html2pdf.js Exporter"]

        UI --> TipTap
        TipTap <--> YClient
        YClient <--> IDB
        TipTap --> LocalAI
        UI --> PDF
    end

    subgraph Backend["Unified Server (Node.js + Express 5 + ws)"]
        HTTP["HTTP Server (Server/server.js)"]
        AuthMW["JWT Middleware (authMiddleware.js)"]
        REST["REST Controllers (Auth, Document, AI)"]
        WSGate["WS Upgrade Gate (Server/Config/yjs.js)"]
        YServer["Secured Yjs Sync & Role Enforcer"]

        HTTP --> AuthMW --> REST
        HTTP -- "upgrade" --> WSGate --> YServer
    end

    subgraph External["Data & External Services"]
        MongoApp[("MongoDB: Users & Documents (Mongoose)")]
        MongoYjs[("MongoDB: cowrite_yjs.ytransactions")]
        Groq["Groq Cloud LLM API"]
        Google["Google OAuth 2.0"]
    end

    UI -- "HTTPS REST + JWT" --> HTTP
    YClient <-- "WSS Binary Frames (?token=JWT)" --> WSGate
    REST --> MongoApp
    YServer <--> MongoYjs
    WSGate -- "Verify Role" --> MongoApp
    REST -- "groq-sdk" --> Groq
    REST -- "google-auth-library" --> Google
```

---

## 3. Technology Stack

| Layer | Technologies | Purpose |
|---|---|---|
| **Frontend UI** | React 19, Vite 6, TailwindCSS 3, React Router 7, React Hot Toast | SPA routing, responsive layout, toast notifications |
| **Rich-Text Editor** | TipTap 2 (`@tiptap/react`, `StarterKit`, custom extensions), ProseMirror | Rich formatting, slash commands, inline comments, diff highlights, smooth caret |
| **Collaboration & Offline** | `yjs`, `y-websocket` (v3 client / v1.5 server), `y-indexeddb` | CRDT state sync, cursor awareness, offline IndexedDB persistence |
| **Backend Server** | Node.js, Express 5, `ws` 8, `cookie-parser`, `cors` | REST API routing and WebSocket upgrade handling |
| **Databases** | MongoDB + Mongoose 8 (`User`, `Document`), `y-mongodb-provider` | Relational/document metadata and binary Yjs transaction log |
| **Authentication** | `jsonwebtoken`, `bcrypt`, `google-auth-library`, `@react-oauth/google` | Email/password & Google OAuth login, 7-day JWTs |
| **AI Integration** | `groq-sdk` (backend), custom `DocumentTrie` + `phraseDictionary` (client) | Ghost-text prediction, inline AI transforms, Doc Copilot sidebar |
| **Document Export** | `html2pdf.js` | Client-side styled PDF export |
| **Testing** | Node.js built-in test runner (`node --test`) | Automated WebSocket auth & role enforcement tests |

---

## 4. Core Architectural Flows

### 4.1 Authentication vs. Authorization Flow
CoWrite cleanly separates **Authentication** (verifying *who* the user is) from **Authorization** (verifying *what* they can do on a document):

```mermaid
sequenceDiagram
    actor Client
    participant Auth as "Auth Controller (/api/auth)"
    participant REST as "Document REST API"
    participant WS as "WS Upgrade Gate (yjs.js)"
    participant DB as "MongoDB"

    Client->>Auth: POST /login or /google-signup
    Auth->>DB: Verify credentials / Google ID token
    Auth-->>Client: 200 OK + HttpOnly Cookie + JWT ({ id })

    Note over Client,WS: REST Request Flow
    Client->>REST: GET/PUT/DELETE /api/documents/:id (Cookie or Bearer JWT)
    REST->>REST: authMiddleware verifies JWT signature
    REST->>DB: Check owner / collaborators / viewers / isPublic
    REST-->>Client: 200 OK (with userRole) or 403 Forbidden

    Note over Client,WS: WebSocket Upgrade Flow
    Client->>WS: WS Upgrade /{docId}?token=JWT
    WS->>WS: Extract & verify JWT (401 if missing/invalid)
    WS->>DB: verifyDocumentAccess(docId, userId)
    alt No access to private doc
        WS-->>Client: HTTP/1.1 403 Forbidden (abortHandshake)
    else Authorized (owner | editor | viewer)
        WS-->>Client: 101 Switching Protocols (bind userRole to conn)
    end
```

### 4.2 Real-Time Sync & Viewer Write-Blocking Flow
Once upgraded, every binary Yjs protocol frame passes through `setupSecureWSConnection`:
1. **SyncStep1 (`0`)**: Server sends document state vector / missing updates (allowed for all roles: `owner`, `editor`, `viewer`).
2. **SyncStep2 (`1`) & Update (`2`)**: Client sends mutations. The server checks `conn.userRole`:
   - If `owner` or `editor`: update is applied to the shared in-memory `Y.Doc`, broadcast to other room connections, and appended to `cowrite_yjs.ytransactions`.
   - If `viewer`: mutation is **dropped** before reaching `Y.Doc`, preventing broadcast or persistence, and the server replies with a `messageAuth` (`2`) `permission-denied` frame.
3. **Awareness (`1`)**: Cursor positions and user presence propagate across the room.

### 4.3 Dual-Persistence & Offline Sync Strategy
CoWrite maintains two persistence channels that reconcile automatically:
1. **Binary CRDT Store (`cowrite_yjs.ytransactions`)**: Real-time source of truth during collaborative editing via `MongodbPersistence` (`y-mongodb-provider`).
2. **HTML Snapshot Field (`Document.content`)**: Updated via `PUT /api/documents/:id` for dashboard metadata, public read-only rendering (`PublicEditor`), and explicit/reconnection saves.
3. **Client IndexedDB (`cowrite-doc-${id}`)**: `IndexeddbPersistence` hydrates the editor offline; `isDirtyWhileOffline` triggers a debounced `PUT /api/documents/:id` 2.5 seconds after WebSocket reconnection + sync.

### 4.4 Three-Tier AI Writing Assistance
1. **Tier 1 (Word Completion - Local, ~60ms debounce)**: `DocumentTrie` indexes all words (length >= 3) in the current document for instant prefix completion.
2. **Tier 2 (Phrase Completion - Local, ~60ms debounce)**: `phraseDictionary` matches common N-gram phrases.
3. **Tier 3 (Sentence Continuation - Cloud, ~250ms debounce or `Ctrl/Cmd+Space`)**: Calls `POST /api/ai/predict` backed by Groq models (`qwen/qwen3.8-27b`, `openai/gpt-oss-20b`, `allam-2-7b` fallback chain).
4. **Heavy Transforms & Doc Copilot**: Calls `POST /api/ai/generate` (`openai/gpt-oss-120b` -> `qwen/qwen3.8-27b`) returning sanitized HTML snippets rendered via diff highlights (`AiHighlight`) or the `AskDocSidebar`.

---

## 5. Data Architecture Overview

```mermaid
erDiagram
    USER ||--o{ DOCUMENT : "owns (owner)"
    USER }o--o{ DOCUMENT : "edits (collaborators)"
    USER }o--o{ DOCUMENT : "reads (viewers)"
    DOCUMENT ||--o{ YTRANSACTIONS : "persists CRDT updates (docName = _id)"

    USER {
        ObjectId _id PK
        string name
        string email UK
        string password "bcrypt hash (optional for Google)"
        string authProvider "local | google"
        date createdAt
        date updatedAt
    }

    DOCUMENT {
        ObjectId _id PK
        string title
        string content "HTML snapshot"
        ObjectId owner FK
        ObjectId[] collaborators "Editor user IDs"
        ObjectId[] viewers "Viewer user IDs"
        boolean isPublic
        date createdAt
        date updatedAt
    }

    YTRANSACTIONS {
        string docName "Document _id"
        bin update "Encoded Yjs binary update"
    }
```

---

## 6. Deployment Topology

| Component | Hosting / Runtime | Notes |
|---|---|---|
| **Frontend** | Netlify (`https://krishan-cowrite.netlify.app`) | Static Vite SPA; connects to backend via `VITE_URL` and `VITE_WEBSOCKET_URL` |
| **Backend + Yjs WS** | Render (`https://cowrite-x48q.onrender.com`) | `Server/server.js` with `app.set('trust proxy', 1)` for secure cross-origin cookies; cold-start monitored by `useServerWakeup` |
| **Database** | MongoDB Atlas | Houses Mongoose models (`User`, `Document`) and `cowrite_yjs` binary update collection |
| **Legacy `yjs-server/`** | Optional standalone WS process (port `1234`) | Retained in repo and updated to wrap `Server/Config/yjs.js`, but not required in production since `Server/server.js` hosts both HTTP and WS on one port |
