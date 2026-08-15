---
project_name: "SnapThread"
sub_system: "Visual Collaboration Core"
document_type: "Technical Architecture & System Design Specification"
status: "Draft / MVP Proposal"
version: "1.0.0"
---

# 🚀 PROJECT OVERVIEW: SNAPTHREAD

### 📝 Project Description
**SnapThread** is a high-performance, real-time asynchronous communication platform designed to close the feedback loop between field operators, engineers, and procurement teams. The system enables users operating on factory floors or remote sites to instantly capture photographs of anomalies, overlay vector-based annotations (such as boundary boxes, arrows, or circles), and instantly spin up contextualized communication threads directly bound to specific spatial coordinates on the asset image. 

By prioritizing a zero-infrastructure footprint and moving visual calculation workloads directly to the client browser, SnapThread bypasses heavy image-processing servers to deliver maximum speed, lower operational costs, and dynamic collaborative scalability under compressed release horizons.
---

# Technical Architecture Design Document
**Project:** SnapThread (Online Manufacturing & Engineering Collaboration Platform)  
**Author:** Lead Systems Architect  

---

## 1. 🎯 Executive Summary & Strategic Approach
This specification details the baseline system architecture for "SnapThread," a real-time asynchronous communication platform optimized for manufacturing floor image collaboration. To accelerate time-to-market and minimize upfront operations, the core design defaults to managed cloud services (PaaS/Serverless), shifting compute and infrastructure provisioning models away from the development team to focus strictly on features.

## 2. 💡 Key Architecture Assumptions
* **Scale & Target Load:** The deployment targets large enterprise customers (500+ on-site personnel per location). Initial focus prioritizes transactional correctness, strict multi-tenant isolation, and data integrity over massive write throughput.
* **Data Payloads:** High-resolution field photographs (PNG/JPEG) range from 5MB to 10MB per file.
* **Network Realities:** Shop-floor operators utilize the system under unstable Wi-Fi or local cellular conditions. The architecture must preserve application state local to the client browser during disconnects.
* **Engineering Velocity:** The architectural layout decouples frontend and backend layers to allow minimal friction during team scaling from 1 to 5+ developers.

## 3. 🥞 Technical Stack Selection
The selected stack balances rapid deployment capabilities with long-term enterprise-grade maintainability.
* **Frontend Framework:** `React.js` with `TypeScript` + `Vite` for ultra-fast compilation and strong type safety.
* **Canvas Processing:** `Konva.js` (HTML5 Canvas wrapper) to handle performant client-side image annotations (drawing circles, dragging text markers) without lagging on lower-end mobile devices or tablets.
* **Backend API:** `Python (FastAPI)` deployed on `AWS Lambda` (via Serverless Framework). FastAPI generates automatic OpenAPI documentation and offers top-tier asynchronous performance.
* **Primary Database:** `Amazon RDS for PostgreSQL`. It provides native support for relational communication threads, transactional integrity, and strong indexing for structural metadata.
* **Storage Layer:** `Amazon S3` with Intelligent-Tiering enabled to automatically optimize storage costs for archived historical images.
* **Real-time Synchronization:** `AWS API Gateway (WebSockets)` to handle bi-directional connection states for instantaneous thread responses.

### 💻 3.1 Code Implementation: S3 Presigned URL Generation API (Python & Boto3)
This logic enables client-side direct binary ingestion, shielding backend computing layers from memory exhaustion:

```python
import uuid
import boto3
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from botocore.config import Config

app = FastAPI()

s3_client = boto3.client(
    's3',
    region_name='ap-northeast-1',
    config=Config(signature_version='s3v4')
)

BUCKET_NAME = "production-operator-attachments-ap-northeast-1"
SUPPORTED_MEDIA_TYPES = {"image/jpeg", "image/png"}

class PresignedUrlRequest(BaseModel):
    organization_id: str
    file_type: str

@app.post("/api/v1/photos/presigned-url")
async def get_presigned_url(payload: PresignedUrlRequest):
    if payload.file_type not in SUPPORTED_MEDIA_TYPES:
        raise HTTPException(status_code=400, detail="INVALID_MEDIA_TYPE")
        
    ext = "jpg" if payload.file_type == "image/jpeg" else "png"
    object_key = f"tenants/{payload.organization_id}/uploads/{uuid.uuid4()}.{ext}"
    
    try:
        url = s3_client.generate_presigned_url(
            'put_object',
            Params={
                'Bucket': BUCKET_NAME,
                'Key': object_key,
                'ContentType': payload.file_type
            },
            ExpiresIn=900 
        )
        return {
            "upload_url": url,
            "object_key": object_key
        }
    except Exception as e:
        raise HTTPException(status_code=500, detail="STORAGE_INIT_FAILED")
```

### 📂 3.2 Enterprise Repository Directory Structure
The workspace enforces a clean, decoupled monorepo pattern to allow independent frontend and serverless backend pipelines:

```text
├── .github/workflows/          # Automated CI/CD pipelines
│   └── deploy.yml
├── backend/                    # Python Serverless Microservices Context
│   ├── src/
│   │   ├── api/                # FastAPI routing endpoints (V1 Core)
│   │   ├── core/               # Security, DB connections, AWS client wrappers
│   │   ├── models/             # SQLAlchemy or SQLModel data definitions
│   │   └── services/           # Business domain processing layers
│   ├── tests/                  # Pytest automated test scripts
│   ├── serverless.yml          # AWS Lambda infrastructure-as-code deployment configuration
│   └── requirements.txt
├── frontend/                   # React Client Ecosystem
│   ├── src/
│   │   ├── components/         # Reusable Canvas overlays & UI parts
│   │   ├── hooks/              # Custom React hooks (Offline synchronization engine)
│   │   └── services/           # WebSocket and REST client instances
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

### 📷 3.3 Client-Side Progressive Image Compression Engine
To reduce data transfer payloads under unstable factory network conditions, the frontend client compresses binary data locally before initializing the presigned upload sequence:
* Raw images (~12MB) are resampled to a 2048x1536 resolution boundary using a bicubic interpolation canvas method.
* The asset is re-encoded into progressive JPEG format using an 80% compression threshold. This shrinks payloads by ~85% (~1.5MB) while keeping target failure evidence (cracks, defects) clear for engineering review, dropping upload windows to under 2 seconds.

## 4. 🗺️ Overall System Architecture Diagram
The architecture leverages a decoupled, serverless ingestion pipeline designed to isolate compute stress and secure multi-tenant data.

```text
[ Remote Operator / Engineer Browser ]
   │
   ├──► (1) Request Presigned URL ──► [ AWS API Gateway (REST) ] ──► [ AWS Lambda ]
   │                                                                      │
   ├──► (2) Direct Binary Upload  ────────────────────────────────────────┼──► [ Amazon S3 ]
   │                                                                      │
   ├──► (3) Post Metadata/Comments ─► [ AWS API Gateway (WebSockets) ]    │
   │                                           │                          │
   │                                           ▼                          ▼
   └───────────────────────────────────► [ Lambda Workers ] ──────► [ Amazon RDS (PostgreSQL) ]
                                               │
                                               ▼
                                     [ Amazon CloudWatch ] ──► [ Slack Alerts ]
```

### 🌊 Core Architectural Workflows
1. **Asynchronous Photo Ingestion:** Browsers bypass backend API memory barriers by executing binary uploads straight to S3 keys using generated presigned links.
2. **Metadata-Driven Annotation:** Coordinates `(x, y, radius)` are committed as isolated JSON rows. Source image assets remain un-mutated to preserve raw digital field evidence.
3. **Reactive Threading Layer:** Connection persistence states are handled by API Gateway WebSockets, invoking execution runtimes only during active message broadcasts.

## 5. 🧮 Database Entity-Relationship Matrix
A structured relational blueprint is chosen to maintain strict referential integrity across organizations, operating facilities, photos, and deep nested message threads.

```text
  +-------------------+          +-------------------+

  |   ORGANIZATIONS   |          |     USERS         |
  +-------------------+          +-------------------+

  | pk: id            |◄-------- | pk: id            |
  |     name          |          | fk: org_id        |
  |     tier          |          |     name          |
  +-------------------+          |     role_type     |
                                 +-------------------+
                                           │
                                           │ 1
                                           ▼ 0..*
  +-------------------+          +-------------------+

  |   PHOTOS          |          |   ANNOTATIONS     |
  +-------------------+          +-------------------+

  | pk: id            |◄-------- | pk: id            |
  | fk: org_id        |          | fk: org_id        |
  | fk: uploaded_by   |          | fk: photo_id      |
  |     s3_bucket_key |          | fk: created_by    |
  |     created_at    |          |     vector_coords | (JSONB)
  +-------------------+          +-------------------+
                                           │
                                           │ 1
                                           ▼ 1
                                 +-------------------+

                                 |   MESSAGE_THREADS |
                                 +-------------------+

                                 | pk: id            |
                                 | fk: org_id        |
                                 | fk: annotation_id |
                                 |     is_resolved   |
                                 +-------------------+
                                           │
                                           │ 1
                                           ▼ 0..*
                                 +-------------------+

                                 |   COMMENTS        |
                                 +-------------------+

                                 | pk: id            |
                                 | fk: org_id        |
                                 | fk: thread_id     |
                                 | fk: user_id       |
                                 |     message_text  |
                                 |     created_at    |
                                 +-------------------+
```

### 🧩 5.1 JSONB Schema Definition for Flexible Vector Annotations
Polymorphic structures (circles, boxes, lines) map coordinates as percentages to remain decoupled from device aspect ratios and hardware camera configurations:

```json
{
  "type": "circle", 
  "bounding_box": {
    "x_min_pct": 12.45,
    "y_min_pct": 45.20,
    "width_pct": 8.50,
    "height_pct": 8.50
  },
  "geometry": {
    "center_x_pct": 16.70,
    "center_y_pct": 49.45,
    "radius_pct": 4.25
  },
  "canvas_meta": {
    "original_width_px": 4032,
    "original_height_px": 3024,
    "exif_rotation_deg": 90,
    "stroke_color": "#FF0000",
    "stroke_width": 3
  }
}
```

## 6. ⚖️ Strategic Technical Trade-offs

| Engineering Choice | Accepted Technical Debt / Risk | Mitigating Justification & Strategy |
| :--- | :--- | :--- |
| **AWS Lambda Compute** | **Cold Starts:** Latency spikes (1-3s) on container initialization. | Operational agility and infrastructure speed outweigh millisecond performance for the MVP phase. Provisioned Concurrency handles spikes later. |
| **PostgreSQL DB** | **Vertical Scaling Limits:** Complex horizontal sharding limits compared to Document datastores. | Domain logic relies strictly on transactional integrity. SQL ensures relational data mapping and joins remain predictable and clean. |
| **Client Canvas Engine** | **Device Inconsistency:** Drift risks across varied display viewports. | Offloading canvas rendering to percents removes complex server-side processing, speeding up development loops. |

## 7. 🔒 Non-Functional Guardrails

### 🛡️ Multi-Tenant Isolation & Role-Based Access Control (RBAC)
Multi-tenant logical separation is enforced at the database tier using **PostgreSQL Row-Level Security (RLS)**. Queries are filtered via context settings bound to active sessions:

```sql
ALTER TABLE photos ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

CREATE POLICY photo_tenant_isolation_policy ON photos FOR ALL USING (org_id = current_setting('app.current_org_id', true));
CREATE POLICY comment_tenant_isolation_policy ON comments FOR ALL USING (org_id = current_setting('app.current_org_id', true));

BEGIN;
SET LOCAL app.current_org_id = 'org_enterprise_tenant_991';
SELECT * FROM photos; 
COMMIT;
```

#### 📋 Functional Role Permission Matrix

| Organizational Role | Photo Operations | Annotation Actions | Thread Rights |
| :--- | :--- | :--- | :--- |
| **Factory Worker** | View shop-floor assets, Initialize direct upload | Create anomaly markers | Append replies to self-initiated threads |
| **Mechanical Engineer** | Full technical catalog visibility | View & write technical annotations | Unrestricted replies, Toggle Resolve state |
| **Procurement Specialist**| View tagged commercial assets | Read annotation metadata | Participate in vendor or price-linked lines |

### 🔄 7.1 Network Resilience & Offline Processing Mode
The client proxy handles local application state during network failures:
1. **IndexedDB Local Cache:** Unsent image blobs and annotation payloads are written to local `IndexedDB` storage when `navigator.onLine === false`.
2. **Background Sync:** A background Service Worker monitors connectivity metrics and flushes cached writes (FIFO order) once connectivity settles.

### 🚀 7.2 DevOps, Testing & CI/CD Pipeline
Deployment automations run via GitHub Actions pipelines (`.github/workflows/deploy.yml`):

```yaml
name: SnapThread Continuous Integration & Deployment
on:
  push:
    branches: [ main ]
jobs:
  quality-gate-and-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.11'
    - run: |
        python -m pip install --upgrade pip
        pip install ruff pytest fastapi boto3
    - run: ruff check .
    - run: pytest
  deploy-to-staging:
    needs: quality-gate-and-test
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: '20'
    - run: npm install -g serverless
    - uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-northeast-1
    - run: serverless deploy --stage staging
```

### 🔄 7.3 Concurrency Control & Secrets Management
* **Concurrency Control:** PostgreSQL Optimistic Concurrency Control (OCC) using an internal `version_id (INT)` field prevents state collision during concurrent edits.
* **Secrets Lifecycle:** Configuration strings are separated from code. RDS instance credentials pull dynamically at application startup from AWS Secrets Manager using local execution IAM Roles.

### 🚨 7.4 Global Exception Handling & System Resilience
1. **Global FastAPI Middleware:** System faults are intercepted at the application edge, translating server failures into structured RFC 7807 problem JSON documents instead of returning database stacks.
2. **Circuit Breaker Integration:** Under database degradation, a gateway circuit breaker trips, shifting ingestion writes to an **Amazon SQS Dead Letter Queue (DLQ)** to guarantee data durability.

```text
[ Amazon SQS DLQ ] ──► (1) Automated Trigger ──► [ AWS Lambda Redrive Worker ]
                                                          │
   ┌──────────────────────────────────────────────────────┴──► (2) Health Check (DB Active?)
   │
   ▼ (3) Process Payload
[ Amazon RDS (PostgreSQL) ] ◄── (5) Success (Acknowledge/Delete Message)
            │
            └──► (4) Failure ──► [ Exponential Backoff + Jitter Retry ] ──► [ Return to DLQ ]
```

### 🔁 7.4.1 Dead Letter Queue (DLQ) Redrive & Re-processing Pipeline
When the primary database recovers from an outage, the system must ingest lagged messages stalled inside the Amazon SQS DLQ without creating a database stampede effect. 
1. **Automated DLQ Redrive Orchestration:** An AWS Lambda Redrive Worker is attached to the SQS DLQ. However, its concurrency triggers are throttled to a minimal rate (e.g., maximum 5 concurrent invocations) to prevent database resource exhaustion during recovery.
2. **Dynamic Downstream Health Verification:** Before pulling messages, the Redrive Worker executes an automated shallow health check probe (`SELECT 1;`) against the PostgreSQL instance. If the connection fails, the process instantly exits, forcing messages to remain safely in the queue.
3. **Idempotent Storage Re-Ingestion:** Since messages can be redriven multiple times, the processing logic relies strictly on Idempotence. The Lambda code uses database upserts (`ON CONFLICT DO NOTHING`) based on the unique `photo_id` or `comment_id` payload markers to avoid duplicate data mutations.
4. **Exponential Backoff & Jitter Fallback:** If individual insert writes encounter temporary locks due to database volume congestion, the worker backs off exponentially using a randomized delay calculation.
5. **Message Acknowledgment & Clean-up:** The message is deleted from SQS only after a verified `COMMIT` transaction returns from PostgreSQL, guaranteeing zero data loss.

### 🚨 7.5 Real-Time Telemetry & Slack Incident Alerting
An **Amazon CloudWatch Alarm** monitors the `ApproximateNumberOfMessagesVisible` SQS metric. If visibility logs surpass 10 uncontained payloads within 5 minutes, an **Amazon SNS** broadcast triggers an **AWS Lambda Notifier**, passing a structured metric card straight to our Slack webhook endpoint:

```json
{
  "text": "🚨 *CRITICAL SYSTEM INCIDENT: INGESTION PIPE FAILURE*",
  "attachments": [
    {
      "color": "#FF0000",
      "fields": [
        { "title": "Target Component", "value": "Amazon SQS DLQ (`prod-ingest-dlq`)", "short": true },
        { "title": "System Status", "value": "🔴 ALARM BREACHED", "short": true },
        { "title": "Stalled Payloads", "value": "34 Messages Pending", "short": true },
        { "title": "Error Context", "value": "Primary RDS PostgreSQL Connection Timeout", "short": false }
      ],
      "footer": "AWS CloudWatch Monitoring Engine"
    }
  ]
}
```

### 🔏 7.6 Physical Storage Immutability & Ransomware Protection
To satisfy strict compliance and prevent malicious data destruction, accidental file deletion, or factory-floor evidence tampering, the following storage guardrails are enforced at the physical cloud tier:
* **Amazon S3 Object Versioning:** Versioning is enabled globally on the bucket. Any delete operation executed via an application bug or an engineer compromise merely creates a "Delete Marker," allowing instantaneous point-in-time state recovery.
* **S3 Object Lock (WORM - Write Once, Read Many):** Strict financial compliance logs and technical audit trails are locked via a compliance retention period of 1 year, making the audit ledger legally immutable.

### ⚡ 7.7 High-Performance Database Connection Pooling via AWS RDS Proxy
Because AWS Lambda instances scale out aggressively and horizontally during shift changes (e.g., hundreds of concurrent factory workers logging issues at 5:00 PM), a standard PostgreSQL instance would collapse due to connection exhaustion (`Too many connections` error). The architecture injects **AWS RDS Proxy** between Lambda and the database cluster:
* **Connection Pooling:** RDS Proxy maintains a warm pool of reusable connections to PostgreSQL, reducing connection overhead and latency by up to 90%.
* **Failover Resilience:** During a multi-AZ database failover, RDS Proxy bypasses normal DNS propagation delays, reducing application-layer connection drop downtime from 30 seconds down to less than 2 seconds.

## 8. 👥 Team Resourcing & Scaling Strategy
As the initial foundational engineer on this system, this architecture directly informs our upcoming immediate hiring requirements:
* **Phase 1 (Month 1 - Validation):** 1 Engineer (Self) focusing on building the core API and setting up S3 and PostgreSQL pipelines.
* **Phase 2 (Month 2 - Speed):** Reassign/Hire **1 Frontend Specialist** to manage complex mobile canvas workflows and **1 Product Engineer** to build out notifications and collaboration threads.
