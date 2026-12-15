# Low-Level Design (LLD): CoWrite

## 1. Repository Module Map

```text
CoWrite/
├── Client/src/
│   ├── App.jsx                        # Lazy-loaded routes (/dashboard, /, /signup, /editor/:id, /public/:id)
│   ├── Pages/
│   │   ├── Dashboard.jsx              # Owned & shared doc listing, create, rename, delete/leave
│   │   ├── Editor.jsx                 # Collaborative TipTap + Yjs + Share Modal + Role Lock + Comments + AI
│   │   ├── PublicEditor.jsx           # Read-only public doc viewer + PDF export
│   │   ├── Login.jsx / Signup.jsx     # Email/password + Google OAuth flows
│   ├── Components/
│   │   ├── AskDocSidebar.jsx          # Drag-resizable (300–760px) Doc Copilot panel
│   │   ├── AIPreviewBubble.jsx        # Accept/Reject diff preview floating bubble
│   │   ├── CollaboratorBar.jsx        # Collaborator invite bar component
│   │   ├── EditorToolbar.jsx          # Editor formatting controls
│   │   └── SlashCommandList.jsx       # Drag-reorderable `/` command palette
│   ├── Extensions/
│   │   ├── TextPredictionExtension.js # 3-tier ghost text autocomplete (Trie, N-Gram, Groq)
│   │   ├── CommentExtension.js        # Inline ProseMirror DecorationSet comment marks & replies
│   │   ├── SmoothCursor.js            # Lerp-animated custom caret (60fps rAF)
│   │   ├── SlashCommands.jsx          # `@tiptap/suggestion` `/` trigger
│   │   ├── AIExtension.js             # In-editor AI command helpers
│   │   ├── AiHighlight.js             # Diff highlight mark for AI changes
│   │   ├── CustomBlocks.js            # Block node customizations
│   │   ├── EditorShortcuts.js         # Custom keyboard bindings
│   │   └── FontStyle.js               # Font size / family textStyle mark attributes
│   ├── Utils/
│   │   ├── textTrie.js                # `DocumentTrie` BFS shortest-word suffix completion
│   │   └── phraseDictionary.js        # Local N-gram phrase completions
│   └── hooks/
│       └── useServerWakeup.js         # `/health` cold-start poller (5s timeout, up to 10 retries)
├── Server/
│   ├── server.js                      # Express app + `http.createServer` + `initYjs(server, db)`
│   ├── Config/
│   │   ├── db.js                      # Mongoose `connect(url)` helper
│   │   └── yjs.js                     # Secured Yjs WS upgrade gate, RBAC, write-blocker, Mongo persistence
│   ├── Controllers/
│   │   ├── authControllers.js         # `signup`, `googleSignup`, `login`, `me`, `logout`
│   │   ├── documentControllers.js     # CRUD, `getPublicDocument`, role-aware collaborator management
│   │   └── aiController.js            # `generateAIResponse`, `predictTextCompletion`
│   ├── Middlewares/
│   │   └── authMiddleware.js          # `verifyToken` (cookie + Bearer fallback)
│   ├── Models/
│   │   ├── userSchema.js              # `User` Mongoose schema
│   │   └── documentSchema.js          # `Document` Mongoose schema + compound indexes
│   ├── Routes/
│   │   ├── authRoutes.js              # `/api/auth/*`
│   │   ├── documentRoutes.js          # `/api/documents*`
│   │   └── aiRoutes.js                # `/api/ai/*`
│   └── tests/
│       └── websocket.test.js          # `node --test` WebSocket auth & RBAC verification suite
└── yjs-server/
    └── yjs-server.js                  # Optional standalone WS runner wrapping `Server/Config/yjs.js`
```

---

## 2. Database Schemas & Indexing

### 2.1 `User` (`Server/Models/userSchema.js`)
| Field | Type | Constraints / Default |
|---|---|---|
| `name` | `String` | Required |
| `email` | `String` | Required, unique, lowercase, regex validated |
| `password` | `String` | `minlength: 8` (controller enforces uppercase, lowercase, digit, special char; bcrypt cost `10`) |
| `authProvider` | `String` | Enum `['local', 'google']`, default `'local'` |
| `timestamps` | `Date` | Auto-managed `createdAt`, `updatedAt` |

### 2.2 `Document` (`Server/Models/documentSchema.js`)
| Field | Type | Constraints / Default |
|---|---|---|
| `title` | `String` | Default `'Untitled Document'` |
| `content` | `String` | Default `''` (HTML snapshot) |
| `owner` | `ObjectId` (`ref: 'User'`) | Required |
| `collaborators` | `ObjectId[]` (`ref: 'User'`) | Editor role list |
| `viewers` | `ObjectId[]` (`ref: 'User'`) | Viewer (read-only) role list |
| `isPublic` | `Boolean` | Default `false` |
| `timestamps` | `Date` | Auto-managed `createdAt`, `updatedAt` |

**Indexes:**
- `{ owner: 1, updatedAt: -1 }`
- `{ collaborators: 1, updatedAt: -1 }`
- `{ viewers: 1, updatedAt: -1 }`

### 2.3 Yjs Persistence (`cowrite_yjs.ytransactions`)
- Managed by `MongodbPersistence` (`y-mongodb-provider`) with `collectionName: 'ytransactions'`, `flushSize: 100`, `multipleCollections: false`.
- `bindState(docName, ydoc)` loads persisted state via `mdb.getYDoc(docName)`, merges initial state, and binds `ydoc.on('update', ...)` to `mdb.storeUpdate(docName, update)`.

---

## 3. REST API Specification

### 3.1 Authentication (`Server/Routes/authRoutes.js` — prefix `/api/auth`)
| Method | Endpoint | Middleware | Request Body / Params | Response / Side Effects |
|---|---|---|---|---|
| `POST` | `/signup` | None | `{ name, email, password }` | `201` `{ user, token }` + `HttpOnly` cookie `token` (7d); `400` weak password; `409` duplicate email |
| `POST` | `/login` | None | `{ email, password }` | `200` `{ user, token }` + `HttpOnly` cookie; `401` invalid password; `404` missing user |
| `POST` | `/google-signup` | None | `{ token, name, email }` | Verifies ID token via `OAuth2Client`; creates user if new; returns `200` `{ user, token }` + cookie |
| `GET` | `/me` | `verifyToken` | — | Sets `Cache-Control: no-store`; returns `200` `{ user: { id, name, email, authProvider } }` |
| `POST` | `/logout` | None | — | Clears `token` cookie (`200`) |

**Cookie Security Config** (`authControllers.js`):
- `httpOnly: true`
- `secure: isProduction` (`NODE_ENV === 'production' || RENDER === 'true'`)
- `sameSite: isProduction ? 'none' : 'strict'`
- `maxAge: 7 * 24 * 60 * 60 * 1000` (7 days)

### 3.2 Documents (`Server/Routes/documentRoutes.js` — prefix `/api`)
| Method | Endpoint | Auth / Role | Request Body | Behavior & Status Codes |
|---|---|---|---|---|
| `GET` | `/documents/public/:id` | Public | — | `404` if missing, `403` if `!doc.isPublic`, `200` sanitized `{ _id, title, content, owner: { name }, updatedAt }` |
| `GET` | `/documents` | `verifyToken` | — | Queries `$or: [{ owner }, { collaborators }, { viewers }]`, sorted `updatedAt: -1` |
| `POST` | `/documents` | `verifyToken` | `{ title?, content? }` | Creates doc with `owner: req.user.id` (`201`) |
| `GET` | `/documents/:id` | `verifyToken` | — | Populates `owner`, `collaborators`, `viewers`; enforces access (`owner \| editor \| viewer \| isPublic`); returns `{ data: doc, userRole, success: true }` |
| `PUT` | `/documents/:id` | `verifyToken` (Owner/Editor) | `{ title?, content?, isPublic? }` | Rejects viewers with `403`; only `owner` may modify `isPublic` |
| `DELETE` | `/documents/:id` | `verifyToken` (Owner only) | — | Deletes doc (`200`); `403` for non-owners |
| `POST` | `/documents/:id/collaborators` | `verifyToken` (Owner only) | `{ email \| userId, role: 'editor' \| 'viewer' }` | Adds or switches user between `collaborators` and `viewers` arrays atomically (`200` `{ collaborators, viewers }`) |
| `DELETE` | `/documents/:id/collaborators/:userId` | `verifyToken` (Owner only) | — | Removes `userId` from both `collaborators` and `viewers`; blocks self-removal (`400`) |
| `DELETE` | `/documents/:id/leave` | `verifyToken` (Non-owner) | — | Removes `req.user.id` from `collaborators` and `viewers`; `403` if owner attempts to leave |

### 3.3 AI Endpoints (`Server/Routes/aiRoutes.js` — prefix `/api/ai`)
| Method | Endpoint | Auth | Request Body | Behavior |
|---|---|---|---|---|
| `POST` | `/generate` | `verifyToken` | `{ text, task, docHTML? }` | Executes Groq prompt (`openai/gpt-oss-120b` fallback to `qwen/qwen3.8-27b`), strips markdown fences/empty `<p>` tags, returns `{ data: htmlString }` |
| `POST` | `/predict` | `verifyToken` | `{ prefix, suffix?, docTitle? }` | Slices `prefix.slice(-120)`, runs Groq (`qwen/qwen3.8-27b` -> `openai/gpt-oss-20b` -> `allam-2-7b`, `max_tokens: 20`, `temperature: 0.2`), returns `{ data: completionText }` |

**Supported `task` values in `generateAIResponse`:**
`summarize_document`, `improve_document`, `change_tone_professional`, `bullet_summary`, `grammar_check`, `ask_document`, `apply_critique`, `format_document`, or default raw prompt.

---

## 4. Secured WebSocket Protocol & RBAC (`Server/Config/yjs.js`)

### 4.1 Token Extraction (`extractToken(request, urlObj)`)
Precedence order on HTTP `upgrade`:
1. URL query parameter: `?token=<jwt>`
2. Request header: `Authorization: Bearer <jwt>`
3. Cookie header: `token=<jwt>` (URL-decoded)

### 4.2 Role Resolution (`getUserDocumentRole(doc, userId)`)
Evaluated in strict priority order:
1. `doc.owner` matches `userId` -> `'owner'`
2. `userId` in `doc.collaborators` -> `'editor'` (or `'viewer'` if sub-object has `role === 'viewer'`)
3. `userId` in `doc.viewers` -> `'viewer'`
4. `doc.isPublic === true` -> `'viewer'`
5. Otherwise -> `null` (rejected with `403 Forbidden`)

### 4.3 Handshake & Binary Frame State Machine

```mermaid
flowchart TD
    A["HTTP Upgrade Request: /{docName}"] --> B{"docName present?"}
    B -- No --> R400["abortHandshake(400 Bad Request)"]
    B -- Yes --> C["extractToken() & jwt.verify()"]
    C -- Missing/Invalid --> R401["abortHandshake(401 Unauthorized)"]
    C -- Valid --> D["verifyDocumentAccess(docName, userId)"]
    D -- Not Found --> R404["abortHandshake(404 Not Found)"]
    D -- Role == null --> R403["abortHandshake(403 Forbidden)"]
    D -- Role resolved --> E["wss.handleUpgrade() & bind conn.userRole"]
    E --> F["setupSecureWSConnection(): Send SyncStep1 + Awareness"]
    F --> G{"Incoming Binary Frame"}
    G -- "type == 1 (Awareness)" --> H["applyAwarenessUpdate()"]
    G -- "type == 0 (Sync): SyncStep1 (0)" --> I["readSyncStep1() -> send SyncStep2"]
    G -- "type == 0 (Sync): SyncStep2 (1) or Update (2)" --> J{"conn.userRole === 'viewer'?"}
    J -- Yes --> K["Drop update + send messageAuth(2) writePermissionDenied()"]
    J -- No --> L["Apply to Y.Doc & broadcast + persist"]
```

### 4.4 Connection Lifecycle & Cleanup
- **Heartbeat**: 30s `setInterval` calling `conn.ping()`. Calls `pingInterval.unref()` so timers never prevent clean process shutdown.
- **Disconnect (`closeConn`)**: Removes `conn` from `doc.conns`, clears controlled awareness IDs via `awarenessProtocol.removeAwarenessStates()`, and when `doc.conns.size === 0` flushes `persistence.writeState()`, destroys the in-memory `Y.Doc`, and deletes it from the `docs` map.
- **HTTP Rejection (`abortHandshake`)**: Sends explicit `HTTP/1.1 <status> <text>` with `Connection: close` and exact `Content-Length` via `socket.end(...)` so WebSocket clients reliably receive status codes (`unexpected-response`).

---

## 5. Frontend Modules & TipTap Extensions

### 5.1 Three-Tier Autocomplete (`TextPredictionExtension.js` + `textTrie.js`)
- **Storage & Debounce**: `localDebounceMs: 60`, `llmDebounceMs: 250`, `minPrefixLength: 2`.
- **Execution Order**:
  1. Skip if selection is non-empty or cursor is inside `codeBlock`.
  2. **Tier 2 (`findPhraseCompletion`)**: Matches phrase prefix against `phraseDictionary`.
  3. **Tier 1 (`DocumentTrie.findCompletion`)**: Extracts trailing word `/([a-zA-Z]{2,})$/` and traverses the in-document Trie using BFS (`_findShortestWord`) to return the shortest suffix.
  4. **Tier 3 (`fetchLLMPrediction`)**: Triggered at `250ms` or immediately on `Mod-Space`, calling `/api/ai/predict` with `AbortController` cancellation for superseded requests.
- **Keyboard Acceptance**: `Tab` or `ArrowRight` (when cursor matches `suggestionPos`) executes `acceptPrediction` in one atomic ProseMirror transaction; `Escape` executes `dismissPrediction`.

### 5.2 Comments (`CommentExtension.js`)
- Maintains `{ comments: Record<id, Comment>, selectedCommentId }` in `editor.storage.comment`.
- Commands: `addComment`, `resolveComment`, `addReply`, `selectComment`.
- Uses a ProseMirror `Plugin` managing an inline `DecorationSet` (`class: 'comment-mark'`, `data-comment-id`) mapped across document transactions via `decorations.map(tr.mapping, tr.doc)`.

### 5.3 Smooth Caret (`SmoothCursor.js`)
- Renders a floating `.cowrite-smooth-caret` DOM element positioned via `view.coordsAtPos(selection.from)`.
- Interpolates `(currentX, currentY)` toward `(targetX, targetY)` with easing factor `0.35` inside `requestAnimationFrame` (`translate3d`), hiding automatically on range selections or blur.

### 5.4 Editor Lifecycle, Offline Sync & Viewer Lock (`Editor.jsx`)
- **Providers**: Instantiates `WebsocketProvider(VITE_WEBSOCKET_URL, id, ydoc, { params: token ? { token } : {} })` and `IndexeddbPersistence('cowrite-doc-' + id, ydoc)`.
- **Offline Dirty Tracking**: `ydoc.on('update', (update, origin) => ...)` marks `isDirtyWhileOffline.current = true` whenever local edits occur while `!navigator.onLine || !provider.wsconnected || !provider.synced`. On `sync`, a `2500ms` debounce flushes `{ title, content }` via `PUT /api/documents/:id`.
- **Presence Activity Fading**: Remote awareness updates clear/set a `3000ms` timeout per `clientID` adding/removing `.inactive` on `[data-client-id]` caret DOM nodes.
- **Role Enforcement**:
  - `userRole` initialized from `GET /api/documents/:id` (`data.userRole`).
  - `editor.setEditable(userRole !== 'viewer')` enforced on load and on `provider.on('permission-denied')`.
  - Share Modal dynamically builds participant list from `owner`, `collaborators` (`editor`), and `viewers` (`viewer`), allowing owners to invoke `POST /api/documents/:id/collaborators` (`handleChangeRole`) or `DELETE /api/documents/:id/collaborators/:userId` (`handleRevokeAccess`).

---

## 6. Automated Testing Design (`Server/tests/websocket.test.js`)

Run via `npm test` (root or `Server/`), invoking `node --test tests/websocket.test.js`.

- **Isolation Strategy**: Starts an ephemeral `http.Server` on port `0` (`server.listen(0)`) with `attachWebSocketServer(server, wss, { getDocument })` using an in-memory `Map` (`mockDocuments`) so tests require zero external MongoDB connection.
- **Test Cases**:
  1. **Unit — `getUserDocumentRole`**: Verifies `'owner'`, `'editor'`, `'viewer'`, `null` (private unauthorized), and `'viewer'` fallback when `isPublic: true`.
  2. **Case 1 — No Token (`401`)**: Connects without `?token=` -> asserts handshake fails with `401 Unauthorized`.
  3. **Case 2 — Unauthorized User (`403`)**: Connects with valid JWT for `user_intruder_404` -> asserts handshake fails with `403 Forbidden`.
  4. **Case 3 — Viewer Write Blocked**: Connects as `viewerId`, sends raw Yjs `messageSync (0)` + `messageYjsUpdate (2)` payload -> asserts server `Y.Text` remains `'Initial base document text.'` and client receives `messageAuth (2)` containing `'viewers cannot write'`.
  5. **Contrast — Owner Write Accepted**: Connects as `ownerId`, sends `messageYjsUpdate` -> asserts `'Authorized Owner Edit!'` is applied to server `Y.Doc`.
