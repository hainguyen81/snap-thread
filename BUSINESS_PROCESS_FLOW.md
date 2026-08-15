# ⚙️ BUSINESS FLOW SPECIFICATION: SNAPTHREAD

### 📑 Business Logic Overview
SnapThread operates on an **Event-Driven Architecture** combined with **Edge Processing** logic. The workflow is designed to decouple heavy binary ingestion from metadata synchronization. By utilizing a Message Queue (Amazon SQS) as a buffer, the system guarantees data durability and high availability even during database performance degradation or peak shift-change loads.

### 🌊 Core Processing Phases
1.  **Direct Ingestion Phase:** The client application performs local image optimization and acquires secure write-access to S3 via Presigned URLs. This offloads bandwidth and memory pressure from the backend API.
2.  **Metadata Synchronization:** Once the binary upload is verified, the client transmits spatial annotation coordinates and thread context to the API. Row-Level Security (RLS) is enforced here to validate multi-tenant boundaries.
3.  **Resilience & Persistence:** All write operations are queued. This allows the system to acknowledge the user's request immediately while a background worker manages transactional commits to RDS PostgreSQL.
4.  **Real-time Propagation:** Upon a successful commit, the system triggers a WebSocket broadcast to notify relevant stakeholders (Engineers, Procurement) without requiring a manual browser refresh.

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 Client App
    participant S3 as 📦 AWS S3
    participant SQS as 📥 Ingest SQS
    participant Srv as ⚙️ Backend (Lambda/RDS)

    Note over App: Phase 1: Local Optimization
    App->>App: Compress Binary & Generate UUID
    
    Note over App, Srv: Phase 2: Ingestion Handshake
    App->>Srv: POST /photos/presigned-url
    Srv-->>App: Return Presigned URL + S3 Key

    Note over App, S3: Phase 3: Direct Stream
    App->>S3: PUT Binary File straight to S3
    S3-->>App: 200 OK (Write Successful)

    Note over App, Srv: Phase 4: Sync Metadata
    App->>Srv: POST /annotations (Coords, Context)
    
    rect rgba(30, 41, 59, 0.95)
        Note right of Srv: Phase 5: Security & Queueing
        Srv->>Srv: Enforce RBAC & RLS Policies
        Srv->>SQS: Dispatch Payload to Queue
        SQS-->>Srv: ACK (Stored)
        Srv-->>App: 202 Accepted (Processing)
    end

    Note over SQS, Srv: Phase 6: Async Persistence
    SQS->>Srv: Execute Transaction Commit
    Srv-->>SQS: Delete Message from Queue

    Note over Srv, App: Phase 7: Real-time Sync
    Srv->>App: Broadcast WS (Instant UI Update)

    opt Outage (Circuit Breaker Tripped)
        SQS->>SQS: Route to Dead Letter Queue (DLQ)
        Note over SQS: Await Redrive when DB is Online
    end
```
