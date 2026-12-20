# EchoDrive — AI Knowledge Drive

An AI-powered cloud file storage, sharing, and knowledge management platform built with **Next.js 14**, **Express.js**, **MongoDB**, **Redis/BullMQ**, **Cloudflare R2**, and a **FastAPI** AI microservice.

Upload documents, organize them into nested folders, share them with expiring links, deduplicate identical files with SHA-256 hashing, run semantic search across file contents, and chat with your documents using Retrieval-Augmented Generation (RAG).

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start (With Docker)](#quick-start-with-docker)
- [Quick Start (Without Docker)](#quick-start-without-docker)
- [Environment Variables](#environment-variables)
- [Service URLs](#service-urls)
- [NPM Scripts](#npm-scripts)
- [Backend REST API Reference](#backend-rest-api-reference)
- [AI Microservice API Reference](#ai-microservice-api-reference)
- [Database Schema Overview](#database-schema-overview)
- [Background AI Processing Pipeline](#background-ai-processing-pipeline)
- [Rate Limiting & Security](#rate-limiting--security)
- [Known Limitations & Implementation Notes](#known-limitations--implementation-notes)
- [Credits](#credits)

---

## Features

### Authentication & Security
- User registration, login, logout, and refresh-token rotation using JWTs stored in `httpOnly`, `sameSite: strict` cookies.
- Password hashing with `bcryptjs` (12 salt rounds).
- Request validation via `zod` (minimum 8-character password on registration).
- Security middleware: `helmet`, configured `cors` with credentials, `compression`, `morgan` logging, and tiered `express-rate-limit` rules.
- Per-user storage quota field defaulting to 15 GB (`DEFAULT_STORAGE_QUOTA_GB`).

### Core Cloud Drive
- **Drag-and-drop uploads** with a global drop overlay and live upload progress panel.
- **Proxied uploads** (`Browser → Express → Cloudflare R2`) to avoid browser CORS configuration issues, alongside legacy presigned-URL endpoints.
- **SHA-256 duplicate detection** — both client-side pre-flight check (`POST /api/files/check-duplicate`) and server-side check during upload to prevent storing duplicate files.
- **Deduplicated permanent deletion** — R2 objects are only deleted when the last MongoDB `File` document referencing that `r2Key` is removed.
- **File operations** — list, inline preview via 5-minute presigned R2 GET URLs, rename, move across folders, star/unstar, soft delete to Trash, restore, and permanent delete.
- **Bulk actions** — multi-select files to bulk move, bulk trash, or download together as `EchoDrive-Export.zip` via `archiver`.
- **Folders & navigation** — nested folder hierarchy with breadcrumb navigation and dedicated views for **Dashboard**, **Recent**, **Starred**, **Shared**, and **Trash**.

### Sharing
- Generate public token-based share links for files (`viewer` / `editor` schema field).
- Optional expiration window (`expiresInDays`) backed by both runtime expiry checks (HTTP `410`) and a MongoDB TTL index.
- View active shares you created and revoke them at any time.
- Public share resolution returns fresh presigned download URLs without exposing internal `r2Key` values.

### AI Pipeline & Knowledge Workspace
- **Text extraction** from `.txt`, `.pdf` (`pypdf`), and `.doc`/`.docx` (`python-docx`) files.
- **Local vector embeddings** using `sentence-transformers` (`all-MiniLM-L6-v2`, 384 dimensions, CPU-friendly, no API key required) chunked via LangChain's `RecursiveCharacterTextSplitter`.
- **AI summarization, auto-tagging, and PII detection** via **Gemini** or **OpenAI** (or an OpenAI-compatible `OPENAI_API_BASE`) — generates a 2–3 sentence summary, up to 5 lowercase topic tags, and a `containsPII` flag.
- **Semantic search** across all non-deleted user files using cosine similarity over stored embedding chunks.
- **RAG chat** scoped to a single file (by ID or name), a folder, or the user's entire drive, returning answers grounded in the top matching document chunks along with source file IDs.

---

## Architecture

```mermaid
flowchart LR
    Client["Next.js 14 Frontend<br/>(client/ :3001)"]
    API["Express.js REST API<br/>(server/ :5000)"]
    AI["FastAPI AI Service<br/>(ai-service/ :8000)"]
    Mongo[("MongoDB<br/>(au-drive :27017)")]
    Redis[("Redis<br/>(BullMQ :6379)")]
    R2[("Cloudflare R2<br/>(S3-compatible)")]
    LLM["Gemini / OpenAI API<br/>(optional)"]

    Client -->|"REST + httpOnly cookies"| API
    API --> Mongo
    API --> Redis
    API --> R2
    API -->|"HTTP /search, /chat,<br/>/extract, /embed, /summarize"| AI
    Redis -->|"file-processing worker"| API
    AI --> Mongo
    AI -.->|"Summary, tags, PII, RAG"| LLM
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** (`client/`) | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Zustand, TanStack Query v5, Axios, Radix UI (`dialog`, `dropdown-menu`), Framer Motion, Lucide Icons, `react-dropzone`, `react-markdown`, `react-syntax-highlighter`, `react-hot-toast` |
| **Backend** (`server/`) | Node.js (>= 20), Express 4, Mongoose 8, BullMQ 5, `ioredis`, AWS SDK v3 (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`), `multer`, `archiver`, `bcryptjs`, `jsonwebtoken`, `zod`, `winston`, `helmet`, `express-rate-limit` |
| **AI Service** (`ai-service/`) | Python (>= 3.11), FastAPI, Uvicorn, Pydantic v2, Motor (async MongoDB), LangChain, `sentence-transformers` (`all-MiniLM-L6-v2`), `pypdf`, `python-docx`, `google-generativeai`, `openai` |
| **Storage & Data** | Cloudflare R2 (object storage), MongoDB (metadata, shares, embeddings), Redis (BullMQ job queue) |
| **Tooling** | npm Workspaces, Docker Compose, ESLint, Prettier, `concurrently`, `nodemon` |

---

## Project Structure

```text
EchoDrive/
├── client/                              # Next.js 14 App Router frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── (auth)/login/            # Login page
│   │   │   ├── (auth)/register/         # Registration page
│   │   │   ├── (drive)/dashboard/       # Main drive, recent, shared, starred, trash
│   │   │   ├── share/[token]/           # Public share page
│   │   │   └── shared/[token]/          # Public share page route
│   │   ├── components/                  # Modals, cards, table, viewer, chat panel, layout
│   │   ├── hooks/                       # useDrive, useFileUploader
│   │   ├── lib/apiClient.ts             # Axios client configured with NEXT_PUBLIC_API_URL
│   │   ├── services/                    # auth, files, folders, shares, ai API wrappers
│   │   ├── store/                       # Zustand stores (auth, selection, ui, upload)
│   │   └── types/                       # TypeScript definitions
│   ├── .env.local.example
│   ├── next.config.js
│   └── package.json                     # Runs `next dev --port 3001`
│
├── server/                              # Express.js REST API + BullMQ worker
│   ├── src/
│   │   ├── config/                      # db.js, r2.js, redis.js
│   │   ├── jobs/file.processor.js       # BullMQ worker for AI processing pipeline
│   │   ├── middleware/                  # auth, error, rateLimiter
│   │   ├── models/                      # User, File, Folder, Share, Embedding, Activity
│   │   ├── modules/
│   │   │   ├── activities/              # Stubbed 501 activity log routes
│   │   │   ├── ai/                      # /api/ai/search, /summarize, /chat proxies
│   │   │   ├── auth/                    # register, login, logout, refresh, me
│   │   │   ├── files/                   # upload, dedup, CRUD, trash/restore, bulk ops
│   │   │   ├── folders/                 # folder CRUD
│   │   │   └── shares/                  # create, list, resolve, revoke share links
│   │   ├── queues/file.queue.js         # BullMQ queue (`file-processing`)
│   │   ├── routes/index.js              # Central route registry
│   │   ├── services/                    # r2.service.js, ai.service.js
│   │   ├── utils/                       # catchAsync.js, logger.js
│   │   ├── app.js                       # Express middleware & routes
│   │   └── server.js                    # Startup & graceful shutdown
│   ├── Dockerfile
│   └── package.json
│
├── ai-service/                          # FastAPI AI microservice
│   ├── app/
│   │   ├── models/schemas.py            # Pydantic request/response models
│   │   ├── routers/                     # extract, embed, summarize, search, chat
│   │   ├── services/
│   │   │   ├── embedding_service.py     # Chunking + all-MiniLM-L6-v2 embeddings
│   │   │   ├── llm_service.py           # Unified Gemini / OpenAI wrapper
│   │   │   ├── rag_service.py           # Placeholder RAG module (active logic is in routers/chat.py)
│   │   │   └── text_extractor.py        # TXT, PDF, DOC/DOCX extraction
│   │   ├── config.py                    # Pydantic settings loader
│   │   └── main.py                      # FastAPI entrypoint & CORS
│   ├── Dockerfile
│   └── requirements.txt
│
├── .env.example
├── docker-compose.yml                   # mongo, redis, server, ai-service
└── package.json                         # Root workspace scripts
```

---

## Prerequisites

- **Node.js** `>= 20` and **npm**
- **Python** `>= 3.11` (for the AI service)
- **Cloudflare R2** account, bucket, and API credentials (required for file upload, preview, download, and permanent delete)
- **Either:**
  - **Docker & Docker Compose** (runs MongoDB, Redis, Express API, and AI service), **or**
  - **MongoDB** (local `mongod` or MongoDB Atlas) + **Redis** (local, WSL, Memurai on Windows, or hosted Redis such as Upstash / Redis Cloud)
- **Optional:** `GEMINI_API_KEY` or `OPENAI_API_KEY` (required for summarization, auto-tagging, PII flagging, and RAG chat)

---

## Quick Start (With Docker)

`docker-compose.yml` starts **MongoDB**, **Redis**, the **Express backend**, and the **FastAPI AI service**. The **Next.js frontend** runs locally via npm.

1. **Clone and configure environment variables:**
   ```bash
   git clone <repo-url>
   cd EchoDrive
   cp .env.example .env
   cp client/.env.local.example client/.env.local
   ```
   Fill in `JWT_SECRET`, `JWT_REFRESH_SECRET`, and your `R2_*` credentials in `.env`. Also set:
   ```env
   FRONTEND_URL=http://localhost:3001
   ```
   *(See [Known Limitations & Implementation Notes](#known-limitations--implementation-notes) for why `3001` is needed.)*

2. **Install JavaScript workspace dependencies:**
   ```bash
   npm install
   ```

3. **Start backend infrastructure & services:**
   ```bash
   docker compose up --build
   ```

4. **Start the frontend (in a separate terminal):**
   ```bash
   npm run dev:client
   ```

---

## Quick Start (Without Docker)

1. **Install dependencies and create env files:**
   ```bash
   cd EchoDrive
   cp .env.example .env
   cp client/.env.local.example client/.env.local
   npm install
   ```
   Update `.env` with `FRONTEND_URL=http://localhost:3001`, strong JWT secrets, `MONGO_URI`, `REDIS_URL`, and your Cloudflare R2 keys.

2. **Ensure MongoDB and Redis are running:**
   - **MongoDB:** Use a local `mongod` instance (`MONGO_URI=mongodb://localhost:27017/au-drive`) or a MongoDB Atlas URI.
   - **Redis:** Run Redis locally / via WSL / Memurai (`REDIS_URL=redis://localhost:6379`) or use a cloud Redis URL.

3. **Terminal 1 — Backend API (`http://localhost:5000`):**
   ```bash
   npm run dev:server
   ```

4. **Terminal 2 — Frontend (`http://localhost:3001`):**
   ```bash
   npm run dev:client
   ```

5. **Terminal 3 — AI Service (optional, `http://localhost:8000`):**
   ```bash
   cd ai-service
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS / Linux:
   # source .venv/bin/activate

   pip install -r requirements.txt
   uvicorn app.main:app --reload --port 8000
   ```
   > On first embedding/search request, `sentence-transformers` downloads `all-MiniLM-L6-v2` (~80 MB). Installing `requirements.txt` also pulls in PyTorch, so expect a larger download and disk footprint.

---

## Environment Variables

### Root `.env` (used by `server/` and `ai-service/`)

| Variable | Default / Example | Required | Description |
|---|---|---|---|
| `NODE_ENV` | `development` | No | Node environment (`development`, `production`, `test`). Controls `secure` flag on auth cookies and request logging. |
| `PORT` | `5000` | No | Port for the Express server. |
| `FRONTEND_URL` | `http://localhost:3000` | Yes | Allowed CORS origin in Express. Set to `http://localhost:3001` when using the default `client` dev script. |
| `MONGO_URI` | `mongodb://localhost:27017/au-drive` | Yes | MongoDB connection string (local or Atlas). |
| `REDIS_URL` | `redis://localhost:6379` | For uploads / queue | Redis connection URL used by `ioredis` and BullMQ. |
| `JWT_SECRET` | — | Yes | Secret for signing access tokens. |
| `JWT_REFRESH_SECRET` | — | Yes | Secret for signing refresh tokens. |
| `JWT_EXPIRES_IN` | `15m` | No | Access token expiration. |
| `JWT_REFRESH_EXPIRES_IN` | `7d` | No | Refresh token expiration. |
| `R2_ACCOUNT_ID` | — | For file ops | Cloudflare Account ID. |
| `R2_ACCESS_KEY` | — | For file ops | Cloudflare R2 access key ID. |
| `R2_SECRET_KEY` | — | For file ops | Cloudflare R2 secret access key. |
| `R2_BUCKET` | `au-drive-files` | For file ops | Cloudflare R2 bucket name. |
| `R2_ENDPOINT` | `https://<account_id>.r2.cloudflarestorage.com` | Reference | Listed in `.env.example`; `r2.js` constructs the endpoint directly from `R2_ACCOUNT_ID`. |
| `R2_PUBLIC_URL` | — | No | Optional public R2 URL. |
| `AI_SERVICE_URL` | `http://localhost:8000` | For AI ops | Base URL of the FastAPI AI service (overridden to `http://ai-service:8000` in Docker Compose). |
| `MAX_FILE_SIZE_MB` | `100` | No | Multer upload buffer limit in MB (note: controller also checks a hard 10 MB cap). |
| `ALLOWED_MIME_TYPES` | *(see `.env.example`)* | No | Declared in `.env.example`; strict MIME enum enforcement is currently commented out in `File.model.js`. |
| `GEMINI_API_KEY` | `""` | Optional | Enables Gemini for summarization, tagging, PII detection, and RAG chat (takes priority over OpenAI). |
| `OPENAI_API_KEY` | `""` | Optional | Fallback LLM provider when `GEMINI_API_KEY` is not set. |
| `OPENAI_API_BASE` | `""` | Optional | Optional custom base URL for OpenAI-compatible providers (used in `ai-service/app/config.py`). |
| `LLM_MODEL` | `gpt-4o-mini` | No | Model name used with the OpenAI-compatible client. |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | No | Local `sentence-transformers` model name (384 dims). |
| `RATE_LIMIT_WINDOW_MS` | `60000` | No | Rate-limit rolling window in milliseconds. |
| `RATE_LIMIT_MAX_GENERAL` | `100` | No | General API request limit per window. |
| `RATE_LIMIT_MAX_AI` | `10` | No | AI route request limit per window. |
| `DEFAULT_STORAGE_QUOTA_GB` | `15` | No | Default per-user quota in GB when creating new users. |

### Frontend `client/.env.local`

| Variable | Default | Description |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | `http://localhost:5000/api` | Express API base URL consumed by `apiClient.ts`, `authStore.ts`, and `next.config.js` rewrites. |
| `NEXT_PUBLIC_APP_NAME` | `AU Drive` | Display name in `client/.env.local.example`. |

---

## Service URLs

| Service | URL | Notes |
|---|---|---|
| **Frontend** | `http://localhost:3001` | Configured via `next dev --port 3001` in `client/package.json` |
| **Backend API** | `http://localhost:5000/api` | Express REST API |
| **Backend Health** | `http://localhost:5000/api/health` | Returns service status JSON |
| **AI Service** | `http://localhost:8000` | FastAPI microservice |
| **AI Swagger Docs** | `http://localhost:8000/docs` | Interactive OpenAPI documentation |
| **AI ReDoc** | `http://localhost:8000/redoc` | Alternative OpenAPI documentation |

---

## NPM Scripts

Run from the root `EchoDrive/` directory:

| Script | Description |
|---|---|
| `npm run dev` | Starts both `server` and `client` concurrently via `concurrently` |
| `npm run dev:server` | Runs Express API with `nodemon` |
| `npm run dev:client` | Runs Next.js dev server on port `3001` |
| `npm run install:all` | Runs `npm install` and installs `ai-service/requirements.txt` |
| `npm run docker:up` | Runs `docker compose up --build` |
| `npm run docker:down` | Runs `docker compose down` |
| `npm run lint` | Runs linting across workspaces |
| `npm run format` | Formats `.js`, `.ts`, `.tsx`, `.json`, and `.md` files with Prettier |

---

## Backend REST API Reference

All endpoints are prefixed with `/api`. Protected routes require a valid JWT access token (via `httpOnly` cookie or `Authorization: Bearer <token>`).

### Health
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/health` | Public | Service health check |

### Auth (`/api/auth`) — 10 req/min
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register a new user (`name`, `email`, `password` ≥ 8 chars) and set auth cookies |
| `POST` | `/api/auth/login` | Public | Authenticate credentials and set auth cookies |
| `POST` | `/api/auth/logout` | Public | Clear access and refresh cookies |
| `POST` | `/api/auth/refresh` | Cookie | Rotate refresh token and issue a new access token |
| `GET` | `/api/auth/me` | Required | Return the authenticated user profile |

### Files (`/api/files`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/files/upload` | Required | Proxied `multipart/form-data` upload (`file`, optional `folderId`) → R2 → MongoDB → BullMQ |
| `POST` | `/api/files/upload-url` | Required | Legacy: generate a 30-min presigned R2 PUT URL (`originalName`, `mimeType`) |
| `POST` | `/api/files/metadata` | Required | Legacy: save metadata after direct R2 upload and enqueue AI processing |
| `POST` | `/api/files/check-duplicate` | Required | Check whether a SHA-256 `contentHash` already exists for the user (`409` on duplicate) |
| `GET` | `/api/files` | Required | List user files (`folderId`, `isStarred`, `isDeleted`, `limit`, `skip`) |
| `GET` | `/api/files/:id` | Required | Get file metadata and a fresh 5-min presigned R2 GET URL |
| `PATCH` | `/api/files/:id` | Required | Update file metadata (`name`, `folderId`, `isStarred`) |
| `DELETE` | `/api/files/:id` | Required | Soft-delete file (move to Trash) |
| `POST` | `/api/files/:id/restore` | Required | Restore a soft-deleted file from Trash |
| `DELETE` | `/api/files/:id/permanent` | Required | Permanently delete MongoDB record and remove R2 object if unshared |
| `POST` | `/api/files/bulk/download` | Required | Stream selected files as `EchoDrive-Export.zip` |
| `PATCH` | `/api/files/bulk/move` | Required | Move multiple files to a target `folderId` (or root) |
| `DELETE` | `/api/files/bulk/delete` | Required | Soft-delete multiple files |

### Folders (`/api/folders`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/folders` | Required | Create a folder (`name`, optional `parentFolderId`) |
| `GET` | `/api/folders` | Required | List folders (`parentFolderId` query param) |
| `PATCH` | `/api/folders/:id` | Required | Rename a folder (`name`) |
| `DELETE` | `/api/folders/:id` | Required | Soft-delete a folder |

### Shares (`/api/shares`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/shares` | Required | Create or update a share link (`resourceId`, `resourceType: "file"`, optional `expiresInDays`) |
| `GET` | `/api/shares` | Required | List active share links created by the current user |
| `GET` | `/api/shares/:token` | Public | Validate share token & expiry, returning file metadata and a presigned URL |
| `DELETE` | `/api/shares/:id` | Required | Revoke a share link (`204 No Content`) |

### AI (`/api/ai`) — 10 req/min (`chat`: 5 req/min)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/ai/search` | Required | Semantic search proxy (`query`, optional `topK`) |
| `POST` | `/api/ai/summarize` | Required | Return stored `summary`, `tags`, and `processingStatus` for a `fileId` |
| `POST` | `/api/ai/chat` | Required | RAG chat proxy (`messages`, optional `fileId`, `folderId`, or `fileName`) |

### Activities (`/api/activities`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/activities` | Required | *Not implemented yet* (returns `501`) |
| `GET` | `/api/activities/file/:id` | Required | *Not implemented yet* (returns `501`) |

---

## AI Microservice API Reference

The FastAPI service runs on port `8000` and allows CORS from `SERVER_URL` (`http://localhost:5000`).

| Method | Endpoint | Request Body | Description |
|---|---|---|---|
| `GET` | `/` | — | Root banner with `/docs` pointer |
| `GET` | `/health` | — | Service health check |
| `POST` | `/extract/` | `{ file_id, file_bytes (base64), mime_type }` | Extracts plain text from TXT, PDF, DOC, or DOCX (other MIME types return empty string) |
| `POST` | `/embed/` | `{ file_id, text, model? }` | Chunks text (size `512`, overlap `50`), generates 384-dim vectors, and stores them in `embeddings` |
| `POST` | `/summarize/` | `{ file_id, text }` | Truncates text to 12,000 chars, calls Gemini/OpenAI, stores `summary`, `tags` (≤ 5), and `containsPII` |
| `POST` | `/search/` | `{ query, user_id, top_k? }` | Embeds query and ranks user files via in-memory cosine similarity (threshold `> 0.2`) |
| `POST` | `/chat/` | `{ messages, user_id, file_id?, folder_id?, file_name? }` | Retrieves top 10 chunks (similarity `> 0.15`) and calls Gemini/OpenAI to generate a grounded reply |

---

## Database Schema Overview

MongoDB collections managed by Mongoose (`server/src/models/`):

- **`User`** — `name`, unique `email`, hidden `passwordHash`, `storageUsed`, `storageQuota`, `isActive`, timestamps.
- **`File`** — `ownerId`, `folderId`, `name`, `size`, `mimeType`, hidden `r2Key`, `isStarred`, `isDeleted`, `deletedAt`, indexed `contentHash`, hidden `textContent`, `summary`, `tags`, `hasPII`, `containsPII`, `processingStatus` (`pending` | `processing` | `done` | `failed`), timestamps.
- **`Folder`** — `ownerId`, `name`, `parentFolderId`, `isDeleted`, `deletedAt`, timestamps.
- **`Share`** — `resourceId`, `resourceType` (`file` | `folder`), `permission` (`viewer` | `editor`), unique `linkToken`, TTL-indexed `expiresAt`, `createdBy`, `isRevoked`, timestamps.
- **`Embedding`** — `fileId`, `chunkIndex` (unique per file), `text`, `vector` (`[Number]`), `model`, timestamps.
- **`Activity`** — append-only schema (`userId`, `action`, `resourceId`, `resourceType`, `metadata`, 90-day TTL on `timestamp`). *(Routes are currently stubbed.)*

---

## Background AI Processing Pipeline

Whenever a file is uploaded, Express enqueues a `process-file` job in BullMQ queue `file-processing` (deduplicated by `jobId: file-<fileId>`, 3 retries with exponential backoff, concurrency `1` to respect LLM rate limits):

```mermaid
flowchart LR
    U["File Uploaded<br/>(R2 + MongoDB)"] --> Q["BullMQ Queue<br/>file-processing"]
    Q --> D["1. Download bytes<br/>from Cloudflare R2 (10–30%)"]
    D --> E["2. POST /extract/<br/>Save textContent (50%)"]
    E --> M{"Text extracted?"}
    M -->|"No"| Done["Mark processingStatus = done (100%)"]
    M -->|"Yes"| Em["3. POST /embed/<br/>Chunk & store 384-dim vectors (75%)"]
    Em --> S["4. POST /summarize/<br/>Summary, tags & PII flag"]
    S --> Done
```

If no LLM API key is configured, `POST /summarize/` returns HTTP `503` and the server worker intentionally swallows it, saving empty summary/tags so extraction and semantic search still complete.

---

## Rate Limiting & Security

- **General `/api/`:** 100 requests/min (configurable via `RATE_LIMIT_MAX_GENERAL`)
- **Auth `/api/auth`:** 10 requests/min
- **AI `/api/ai`:** 10 requests/min (configurable via `RATE_LIMIT_MAX_AI`)
- **Chat `/api/ai/chat`:** 5 requests/min
- **Data exposure safeguards:** `passwordHash`, `r2Key`, and `textContent` use Mongoose `select: false` so they are omitted from normal API responses; file downloads rely on short-lived (5-minute) presigned R2 URLs.

---

## Known Limitations & Implementation Notes

- **Frontend port vs. CORS default:** `client/package.json` runs `next dev --port 3001`, whereas `.env.example` and `server/src/app.js` default `FRONTEND_URL` to `http://localhost:3000`. Set `FRONTEND_URL=http://localhost:3001` in `.env` (or change the client dev script) so credentialed cross-origin requests succeed.
- **Redis during uploads:** If Redis is unreachable at startup, `server.js` logs a warning and starts without the worker. However, `files.controller.js` calls `await enqueueFileProcessing(...)` without a `try/catch`, so uploads will fail or hang unless Redis is running.
- **Hardcoded DB name in AI service:** The FastAPI routers (`embed.py`, `summarize.py`, `search.py`, `chat.py`) explicitly select `client["au-drive"]`. If you change the database name in `MONGO_URI`, update `get_db()` in those routers to match.
- **Upload size limit discrepancy:** `files.routes.js` configures Multer using `MAX_FILE_SIZE_MB` (default `100` MB), while `files.controller.js` enforces a `10 MB` maximum on both `/upload` and `/metadata`.
- **In-memory vector search:** Semantic search and RAG chat currently load all embedding vectors for a user/scope from MongoDB and compute cosine similarity in memory (`numpy`). For large-scale production workloads, migrate to MongoDB Atlas Vector Search or a dedicated vector database.
- **Unfinished stubs:**
  - Folder sharing returns HTTP `501` (`shares.service.js`); only file sharing is implemented.
  - `/api/activities` and `/api/activities/file/:id` return HTTP `501` (`activities.routes.js`).
  - `@bull-board/api` and `@bull-board/express` are installed in `server/package.json`, though no `/admin/queues` dashboard route is currently mounted in `server/src/app.js`.
  - Gemini integration in `ai-service/app/services/llm_service.py` initializes `model_name="gemini-3.5-flash"`.

---

## Credits

This project is based on [AkhilK004/EchoDrive](https://github.com/AkhilK004/EchoDrive).
