# Product Requirements Document (PRD): CoWrite

## 1. Executive Summary
**CoWrite** is a real-time collaborative rich-text document editor designed for teams and individual writers. It combines CRDT-backed multi-user editing (via Yjs and WebSockets), offline-first local persistence, role-based access control, threaded inline comments, Notion-style slash commands, multi-tier AI writing assistance (autocomplete, inline transforms, and a resizable "Doc Copilot" sidebar), and instant PDF/public link sharing.

---

## 2. Problem Statement
Traditional document tools either suffer from merge conflicts during simultaneous editing, lack intelligent context-aware writing tools out of the box, or require heavy infrastructure setup. Teams need a responsive, lightweight collaborative editor where:
- Multiple users can edit the same document concurrently without conflicts, with visible live presence and named cursors.
- Offline edits are preserved locally and synchronized automatically upon reconnection.
- Access is strictly enforced at both the HTTP API and WebSocket layers across distinct permission tiers (`Owner`, `Editor`, `Viewer`).
- AI capabilities assist with drafting, proofreading, summarizing, and completing text inline without breaking document flow.

---

## 3. Target Personas

| Persona | Description | Primary Needs |
|---|---|---|
| **Document Owner** | Creator of a document managing a team or project spec | Create/delete docs, invite collaborators as Editor or Viewer, change roles dynamically, revoke access, toggle public link sharing |
| **Editor (Collaborator)** | Team member actively co-authoring content | Real-time co-editing, live cursors, slash commands, inline comments, AI transforms/copilot, offline editing |
| **Viewer** | Stakeholder, reviewer, or external reader | Real-time read-only sync, clear "Viewing only" indicator, PDF export, zero accidental or unauthorized mutations |
| **Guest / Public Reader** | Unauthenticated or non-invited user viewing a shared public link (`/public/:id`) | Clean read-only view of public documents and PDF download |

---

## 4. Product Scope & Functional Requirements

### 4.1 Authentication & Account Management
- **FR-1.1 Email/Password Signup & Login**: Users can register and sign in via `/api/auth/signup` and `/api/auth/login`. Passwords require at least 8 characters including uppercase, lowercase, number, and special character, hashed with `bcrypt`.
- **FR-1.2 Google OAuth**: Users can sign up/sign in via Google OAuth (`/api/auth/google-signup`), verified server-side via `google-auth-library`.
- **FR-1.3 Session Management**: Authenticated sessions issue a 7-day JWT returned in the response body (stored in `localStorage` for cross-origin API/WebSocket use) and set as an `HttpOnly` cookie (`token`). Sessions can be queried via `GET /api/auth/me` and cleared via `POST /api/auth/logout`.

### 4.2 Document Management (Dashboard)
- **FR-2.1 Document Listing**: Authenticated users see all documents where they are `owner`, `collaborators` (editor), or `viewers`, sorted by `updatedAt` descending (`GET /api/documents`).
- **FR-2.2 Document Creation & Editing**: Users can create documents (`POST /api/documents`) and update titles/content/visibility (`PUT /api/documents/:id`).
- **FR-2.3 Role-Aware Deletion & Leaving**:
  - Owners can permanently delete documents (`DELETE /api/documents/:id`) with a warning that collaborators will lose access.
  - Collaborators/viewers can leave a shared document (`DELETE /api/documents/:id/leave`) without affecting the owner's copy.

### 4.3 Real-Time Collaborative Editing & Offline Sync
- **FR-3.1 Conflict-Free Co-Editing**: Simultaneous edits synchronize over WebSockets using **Yjs CRDTs** integrated with **TipTap (ProseMirror)**.
- **FR-3.2 Live Presence & Cursors**: Active users appear in the header presence bar, and remote selections render with deterministic user-specific colors, names, and automatic 3-second inactivity fading.
- **FR-3.3 Offline-First Persistence**: Local document state persists in the browser via **IndexedDB** (`y-indexeddb`). Edits made offline are queued locally, tracked via dirty flags, and flushed to the server upon reconnection with sync state indicators (`synced`, `saving`, `offline`).
- **FR-3.4 Durable Server Persistence**: Yjs updates are persisted to MongoDB (`cowrite_yjs.ytransactions`) via `y-mongodb-provider`.

### 4.4 Rich-Text Formatting, Slash Commands & Links
- **FR-4.1 Formatting Controls**: Bold, italic, underline, strikethrough, headings (H1–H6), font family, font size, text color picker, alignment (left, center, right, justify), undo/redo, and full-width/page layout toggle.
- **FR-4.2 Notion-Style Slash Commands (`/`)**: Typing `/` opens a keyboard-navigable command palette (Headings, lists, blockquote, code block, divider, AI actions) with drag-and-drop custom command ordering persisted in `localStorage`.
- **FR-4.3 Hyperlinks**: `Ctrl/Cmd + K` or toolbar link action opens a link modal; clicking links reveals a Google Docs-style floating preview card with open, edit, copy, and remove actions.

### 4.5 Security & Role-Based Access Control (RBAC)
- **FR-5.1 WebSocket Handshake Authentication**: Every WebSocket upgrade request must carry a valid JWT (query param `?token=`, `Authorization: Bearer`, or `token` cookie). Missing/invalid tokens abort the handshake with `HTTP 401 Unauthorized`.
- **FR-5.2 WebSocket Upgrade Authorization**: The server checks the user's role on the target document (`owner`, `editor`, `viewer`, or `viewer` if `isPublic: true`). Users without access are rejected with `HTTP 403 Forbidden` (or `404 Not Found` if missing).
- **FR-5.3 Server-Side Write Blocking for Viewers**: Incoming Yjs sync write frames (`SyncStep2` and `Update`) from `viewer` connections are blocked server-side, returning a `y-protocols/auth` `permission-denied` frame without mutating or broadcasting document state.
- **FR-5.4 Share Modal & Dynamic Role Management**: Owners can invite users by email as `Editor` or `Viewer`, promote/demote existing members between `Editor` and `Viewer`, or revoke access (`DELETE /api/documents/:id/collaborators/:userId`).
- **FR-5.5 Client-Side Viewer Lock State**: When `userRole === 'viewer'` (or upon receiving `permission-denied`), the UI displays a `"Viewing only"` pill, replaces the formatting toolbar with a read-only banner, hides the Save button, and sets `editor.setEditable(false)`.

### 4.6 Comments & Collaboration Feedback
- **FR-6.1 Threaded Inline Comments**: Editors can highlight text to attach comments (`CommentExtension`), post replies in the right margin (`Enter` to post, `Shift+Enter` for newline), and resolve threads immediately.

### 4.7 AI-Powered Writing Assistance (Groq)
- **FR-7.1 Inline Text Prediction (Ghost Text)**: Three-tier autocomplete engine combining in-document Trie word completion (`DocumentTrie`), local N-Gram phrase matching (`phraseDictionary`), and LLM sentence continuation (`POST /api/ai/predict`), accepted via `Tab` / `ArrowRight` or triggered manually via `Ctrl/Cmd + Space`.
- **FR-7.2 In-Document AI Actions & Diff Review**: Summarize, bullet summary, improve writing, professional tone, grammar/spelling check, format document, and custom prompts (`POST /api/ai/generate`), previewed with visual diff highlights (`AiHighlight`) and **Accept / Reject** controls.
- **FR-7.3 Doc Copilot Sidebar**: Collapsible, drag-resizable right-hand panel (`AskDocSidebar`) with multi-line input, quick-query pills, **Insert into doc**, and **Apply corrections to doc** (`apply_critique`).

### 4.8 Export & Public Sharing
- **FR-8.1 PDF Export**: Client-side styled PDF export using `html2pdf.js`.
- **FR-8.2 Public Read-Only Links**: Owners can toggle `isPublic` to expose a sanitized read-only preview at `/public/:id` (`GET /api/documents/public/:id`).

---

## 5. Non-Functional Requirements

| Category | Requirement | Implementation / Target |
|---|---|---|
| **Security** | Zero unauthenticated or unauthorized WebSocket room joins | Enforced at HTTP `upgrade` in `Server/Config/yjs.js` before upgrading socket |
| **Security** | Viewer write isolation | Verified by automated test suite (`npm test` in root / `Server/`) |
| **Latency** | Instant local text prediction | Tier 1/2 local Trie + N-gram debounce at `60ms`; Tier 3 LLM debounce at `250ms` |
| **Availability / Cold Starts** | Graceful handling of Render backend sleep | `useServerWakeup` hook pings `/health` on mount and surfaces loading/ready status |
| **Offline Resilience** | Zero data loss during transient disconnects | `IndexeddbPersistence` + reconnection flush to MongoDB |
| **Code Splitting** | Fast initial page load | Route-level `React.lazy` for `Dashboard`, `Editor`, and `PublicEditor`; dynamic import for `html2pdf.js` |

---

## 6. Success Metrics & Verification Criteria
- **Automated Security Verification**: `npm test` executes `Server/tests/websocket.test.js` and passes all test cases (role determination unit test, 401 no-token rejection, 403 unauthorized rejection, viewer write blocking with `permission-denied`, and owner write acceptance).
- **Build Integrity**: `Client` builds cleanly via `vite build` (`npm run build`).
- **End-to-End UX**: Owners can invite/switch roles between Editor and Viewer, and Viewers experience a locked read-only editor enforced at both UI and WebSocket layers.

---

## 7. Out of Scope / Future Enhancements
- Document version history snapshots / time-travel restore UI.
- Real-time persistent comment storage in a dedicated MongoDB comments collection (currently stored inside TipTap extension state / document content).
- Folder hierarchy and full-text search across documents on the dashboard.
- Fine-grained per-section permissions or comment-only role.
