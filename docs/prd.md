# ITFlow Mobile Product Requirements Document (PRD)

## Version History
- **Version 1.1** | **Date:** November 06, 2025 | **Author:** @Pescado_Roatan  
  (Updated with enhanced focus on sync architecture for efficiency, robustness, and scalability, including AI hooks.)

## 1. Executive Summary

**ITFlow Mobile** is a native cross-platform mobile application (iOS & Android) that brings the full power of the open-source ITFlow PSA to field technicians and MSP engineers in real time. By extending the existing ITFlow REST API and adding mobile-optimized endpoints, the app enables **on-site ticket management, offline-first workflows, client/asset context, and instant documentation**—all without needing a laptop.

This PRD defines the **MVP (Minimum Viable Product)** focused on **Ticketing + Client Context**, with a roadmap for **Assets, Time Tracking, Invoicing, and Notifications**. Special emphasis is placed on the sync system to ensure it's efficient (low resource use), robust (works on first implementation with proven patterns), and scalable (modular for future features like AI integrations).

> **Success Metric (MVP)**: 80% of field actions (view/create/update/close ticket) completed in < 60 seconds on mobile.

## 2. Vision & Objectives

| Goal | Description |
|------|-------------|
| **Primary** | Empower field techs to resolve tickets faster with full context and zero friction. |
| **Secondary** | Reduce office dependency, improve SLA compliance, and increase billable time capture. |
| **Business** | Increase ITFlow adoption in MSPs with mobile teams; contribute API improvements upstream. |

## 3. Target Users & Personas

| Persona | Role | Pain Points | Needs |
|---------|------|-------------|-------|
| **Alex – Field Technician** | On-site engineer | No laptop, slow email updates, missing asset info | Quick ticket access, photo upload, offline create |
| **Jordan – Service Manager** | Coordinates team | Can’t see real-time status, delayed time logs | Push alerts, live map of open tickets |
| **Taylor – Admin** | Sets up clients/assets | Techs forget to log time | Auto-time tracking, required fields on close |

## 4. Core Features (MVP – Ticketing + Client Context)

### 4.1 Authentication & Onboarding
- Login via **ITFlow API Key** (generated in web UI).
- Auto-configure base URL (default: `https://your-itflow.com`).
- First-time sync: Download assigned clients & recent tickets.
- Biometric lock (Face ID / Fingerprint).

### 4.2 Dashboard (Home)
- **My Open Tickets** (assigned to me, sorted by priority/due).
- **Today’s Schedule** (calendar events from ITFlow).
- **Quick Actions**: New Ticket, Scan QR, Sync Now.
- **Badge Counts**: Unread comments, overdue tickets.

### 4.3 Ticket Management

| Feature | API Mapping | Offline Support |
|---------|-------------|-----------------|
| **List Tickets** | `GET /api/v1/tickets?assigned_to_me=1&status=open,in_progress&per_page=20` | Cached in Hive |
| **Filter & Search** | Query params + local search | Full offline search |
| **Create Ticket** | `POST /api/v1/tickets` | Draft → Queue → Sync |
| **View Detail** | `GET /api/v1/tickets/{id}?include=client,assets,comments,time_entries,attachments` | Full offline view |
| **Update Status / Priority / Assignee** | `PUT /api/v1/tickets/{id}` | Queue changes |
| **Add Comment** | `POST /api/v1/tickets/{id}/comments` | With @mentions |
| **Log Time** | `POST /api/v1/tickets/{id}/time` | Timer + manual |
| **Attach Photo/File** | `POST /api/v1/tickets/{id}/attachments` (multipart) | Compress & queue |
| **Close Ticket** | `PUT /api/v1/tickets/{id}` + required close notes | Prompt for time/photo |

### 4.4 Client & Asset Context
- **Client Card**: Name, address, contacts, map link, recent tickets.
- **Asset List**: Linked hardware/software, warranty, QR code.
- **QR/Barcode Scan** → Auto-pull asset + open new ticket.
- **Offline Client DB**: Last 50 clients + assets (auto-prune).

### 4.5 Offline-First Sync Architecture
#### Key Principles
- **Efficiency**: Minimize network calls (delta sync only), compress data (e.g., gzip JSON), and batch operations. Target < 100ms local ops, < 5s full sync on 4G.
- **Robustness**: Use idempotent operations (retry on failure), optimistic UI (instant local updates), and automated testing (e.g., integration tests for sync edge cases like network flap).
- **Scalability**: Modular layers (e.g., pluggable adapters for new entities like AI features). Support growing data volumes (e.g., 10k+ tickets) via indexed Hive queries and pagination. Future AI: Sync AI-generated insights (e.g., ticket auto-tags via on-device ML) as metadata fields, with hooks for server-side AI via API extensions.

#### Core Components
1. **Local Storage**: Hive (NoSQL, fast, encrypted).
   - Boxes: `ticketsBox`, `clientsBox`, `queueBox` (for pending actions), `syncMetadataBox` (last sync TS, tokens).
   - Indexing: On `id`, `updated_at`, `client_id` for O(1) queries.
   - Pruning: Auto-delete resolved tickets > 30 days old to keep DB < 100MB.

2. **Sync Engine**: Custom `SyncService` class using Isolate for background processing (avoids UI blocking).
   - **Modes**:
     - **Foreground Sync**: Pull-to-refresh or on app resume.
     - **Background Sync**: Via `workmanager` (periodic every 15min when online, or on connectivity change).
   - **Delta Sync**: Fetch only changes with `?since=last_sync_ts` (extend API if needed).
   - **Queue System**: For offline actions (e.g., create/update). Use JSON-serialized "operations" (e.g., `{type: 'create_ticket', payload: {...}, retry_count: 0}`).
     - Process FIFO, with exponential backoff retries (up to 5 attempts).
   - **Conflict Resolution**: 
     - Compare `updated_at` timestamps: Server wins on ties.
     - For merges (e.g., concurrent comments): Append local changes + notify user ("Merged with server update").
     - AI-Specific: If adding AI features (e.g., Gemini Nano for local summarization), store as non-conflicting metadata (e.g., `ai_summary` field) and sync as optional.

3. **Network Layer**: Dio with interceptors.
   - Auth: Bearer token.
   - Compression: Gzip on requests/responses.
   - Error Handling: Catch 4xx/5xx, queue for retry; offline detection via `connectivity_plus`.

4. **AI Scalability Hooks**:
   - **Data Model**: Use flexible Hive types (e.g., Map<String, dynamic> for entities) to add AI fields without schema migrations (e.g., `ticket.ai_insights: {sentiment: 'negative', auto_tags: ['hardware', 'urgent']}`).
   - **Sync Extensions**: Add API params like `?include_ai=true` for server-side AI (e.g., integrate Grok API in your ITFlow fork).
   - **On-Device AI**: Use `google_ml_kit` or `tflite_flutter` for lightweight models (e.g., classify ticket urgency). Sync results as patches.
   - **Future-Proof**: Engine supports "plugins" (e.g., `AISyncPlugin` interface) for new features without touching core sync logic.

#### Efficiency & Performance Targets
- **Battery/Network**: Background sync only on Wi-Fi (configurable); use WebSockets for real-time if scaling to v2 (via API webhook).
- **Scalability Metrics**: Handle 1k concurrent ops/sec locally; cloud-scale via sharded DB in ITFlow backend.
- **Testing for "First-Try" Success**: 
  - Unit: Mock Dio/Hive for happy/sad paths.
  - Integration: Flutter Driver tests simulating offline → online.
  - Edge Cases: No network, partial sync, DB corruption (auto-repair via Hive compaction).

## 5. API Extensions Required (Your Fork)

| Endpoint | Method | Purpose | Priority |
|----------|--------|---------|----------|
| `GET /api/v1/tickets/sync` | GET | Delta sync: `?since=ts&assigned_to_me=1` | High |
| `POST /api/v1/tickets/batch` | POST | Bulk create/update (array of operations) | High |
| `GET /api/v1/clients/{id}/assets` | GET | Mobile-optimized asset list | Medium |
| `POST /api/v1/webhooks/register` | POST | Device token for push | Future |
| `GET /api/v1/tickets/unread-count` | GET | Badge sync | Medium |

> **Implementation**: Add to `routes/api.php` and `TicketController.php` in your fork. Generate OpenAPI spec post-MVP.

## 6. Tech Stack

| Layer | Technology | Why? |
|-------|------------|------|
| **Mobile App** | Flutter 3.24+ (Dart) | Cross-platform efficiency. |
| **State Management** | Riverpod 2.0 | Reactive and scalable. |
| **Local DB** | Hive + hive_flutter | 10x faster than SQLite for mobile; auto-encryption. |
| **HTTP Client** | Dio + Interceptors (auth, retry) | Robust networking. |
| **Image Handling** | `image_picker`, `image_compressor` | Mobile-friendly uploads. |
| **Push Notifications** | Firebase Messaging (FCM) | Reliable alerts. |
| **QR/Barcode** | `mobile_scanner` | Quick asset linking. |
| **Maps** | `google_maps_flutter` | Client location context. |
| **Sync Engine** | Custom Dart Isolate + Workmanager | Efficient background, non-blocking. |
| **Queue** | `queue` package + Hive | Reliable, persistent. |
| **Connectivity** | connectivity_plus | Detect online/offline seamlessly. |
| **AI Hooks** | google_ml_kit (initial) | On-device for privacy; scalable to server AI. |
| **Build** | Codemagic / Fastlane | CI/CD for releases. |
| **Backend (Fork)** | PHP 8.1, Laravel-style routes, MariaDB | Aligns with ITFlow. |

## 7. User Flows (MVP)

### Flow 1: Tech Arrives On Site
1. Open app → Dashboard shows 3 open tickets for client.
2. Tap ticket → Full detail (cached).
3. Start timer → Log time.
4. Take photo → Attach (compressed).
5. Add comment: “Replaced RAM, testing”.
6. Close ticket → Prompt: “Log time? Add photo?”.
7. Sync on Wi-Fi → All uploaded.

### Flow 2: No Signal
1. Create draft ticket offline.
2. Add 3 photos + voice note (future).
3. App queues actions.
4. On reconnect → Auto-sync with progress.

### Flow 3: Offline Ticket Creation & Sync
1. No signal: Create ticket → Saved locally (optimistic UI shows it in list).
2. Add comment/time/photo → Queued as ops.
3. On reconnect: Background sync uploads queue → UI refreshes with server IDs.
4. Conflict? Prompt: "Server changed status—keep local or merge?"

### Flow 4: Scalable AI-Enhanced Sync (v2 Example)
1. Local AI analyzes ticket text → Adds `ai_summary`.
2. Sync uploads patch → Server validates/enriches with Grok AI.
3. Pull delta → UI shows enhanced insights without full re-fetch.

## 8. Non-Functional Requirements

| Requirement | Standard |
|-------------|----------|
| **Performance** | Ticket list < 1s (cached), sync < 10s (50 actions). |
| **Security** | API key in `flutter_secure_storage`, HTTPS only. |
| **Accessibility** | WCAG 2.1 AA, dynamic text, voiceover. |
| **Reliability** | 99% sync success, retry with exponential backoff. |
| **Battery** | < 5% drain per hour in background. |

## 9. MVP Scope & Roadmap

| Phase | Features | Timeline | Sync Focus |
|-------|----------|----------|------------|
| **MVP (v1.0)** | Auth, Dashboard, Ticket CRUD, Offline Sync, Client Context, QR Scan | 8 weeks | Delta pulls, basic queue. |
| **v1.1** | Time tracking timer, batch actions, API extensions | +4 weeks | Exponential retries, compression. |
| **v1.2** | Push notifications, asset management, map view | +6 weeks | Workmanager integration. |
| **v2.0** | Invoicing, recurring tickets, voice notes, AI features (e.g., auto-tag) | Post-MVP | Extensible data/sync plugins. |

## 10. Success Metrics (Post-Launch)

| Metric | Target |
|--------|--------|
| **DAU/MAU** | > 60% |
| **Ticket Close Time** | Reduced by 40% vs web |
| **Time Logged On Site** | > 90% of billable time |
| **Crash-Free Sessions** | > 99.5% |
| **App Store Rating** | ≥ 4.5 |

## 11. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| API not mobile-friendly | Fork + extend early; write OpenAPI spec. |
| Offline sync conflicts | Use `updated_at` + server wins; prompt user. |
| Large photo uploads | Compress to < 1MB, queue, Wi-Fi only. |
| ITFlow updates break fork | Maintain `upstream` remote, rebase regularly. |
| Sync fails on first try (e.g., race conditions) | Use proven patterns (code snippets provided); run REPL tests pre-implementation. |
| Inefficient at scale (e.g., large queues) | Batch limits (50 ops max); async processing. |
| AI bloat | Lazy-load AI modules; sync only deltas. |

## 12. Open Source & Contribution
- **Mobile App**: MIT License on GitHub (`itflow-mobile`).
- **API Extensions**: Contribute non-breaking changes upstream via PR.
- **Spec Kit**: Use `/specify` to generate:
  - User stories → GitHub Issues.
  - API contracts → `openapi.yaml`.
  - Task breakdown → Project board.

## 13. Next Steps (Immediate)
1. **Fork ITFlow** → Add `sync` and `batch` endpoints.
2. **Init Spec Kit** in `itflow-mobile` repo:
   ```bash
   uvx --from git+https://github.com/github/spec-kit.git specify init itflow-mobile --ai copilot