# Clarity Rx (The Guardian)

## AI-Powered Medical Prescription Assistant — Project Report

---

**Student Name:** Deepali Kumari
**Student ID:** 2025TM93210
**Course Name:** Full Stack Application Development
**Submission Date:** May 9, 2026

---

## 1. Problem Statement

### What Issue Does This System Solve?

Medical prescriptions in India and many developing markets are still handwritten, often with poor legibility. Patients face four critical problems:

1. **Illegible handwriting** leads to misinterpreted dosages and incorrect dispensing at pharmacies.
2. **Drug-Drug Interactions (DDIs)** between newly prescribed and existing medicines cause adverse reactions that go unnoticed.
3. **Food and lifestyle interactions** (e.g., alcohol with antibiotics, grapefruit with statins) are rarely communicated.
4. **Cost burden**: Patients are unaware that cheaper generic alternatives exist for many branded drugs.

Additionally, when a patient takes self-prescribed Over-The-Counter (OTC) medicines, there is no automated way to verify whether they conflict with their existing prescription.

### Why Is It Useful?

**Clarity Rx (The Guardian)** combines Vision AI (Google Gemini), retrieval-augmented generation (Pinecone + LangGraph), and a clinical knowledge base to:

- Convert messy handwritten prescriptions into structured, machine-readable data.
- Run a **Guardian Safety Shield** that automatically checks every uploaded prescription for DDIs, food interactions, lifestyle warnings, and generic alternatives.
- Provide a **multilingual conversational AI** (English / Hindi / Tamil etc.) that lets patients ask questions like *"Can I drink coffee with this medicine?"*.
- Maintain a **personalized OTC checker** that warns patients before they self-medicate.

The result is a clinical-grade safety net that improves patient outcomes, reduces medication errors, and democratizes access to pharmacological knowledge.

---

## 2. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    React + Vite Frontend                        │
│        (Login, Dashboard, FileUpload, Chat, OTC List)           │
│                       Port :5173                                │
└──────────────────────────────┬──────────────────────────────────┘
                               │ REST / JSON over HTTP
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FastAPI Backend (Python)                     │
│   /api/auth   /api/prescriptions   /api/chat   /api/otc         │
│                       Port :8000                                │
└────┬────────────────┬──────────────────┬──────────────────┬─────┘
     │                │                  │                  │
     ▼                ▼                  ▼                  ▼
┌─────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ MongoDB │   │   Pinecone   │   │   Gemini     │   │  LangGraph   │
│  Atlas  │   │ Vector Index │   │ Vision + LLM │   │  RAG Engine  │
│ (Cloud) │   │  (Cloud)     │   │  (Cloud)     │   │  (In-Proc)   │
├─────────┤   ├──────────────┤   ├──────────────┤   ├──────────────┤
│ Users   │   │ prescription │   │ Image OCR    │   │ Multi-step   │
│ Sessions│   │   -index     │   │ Embeddings   │   │ reasoning    │
│ Messages│   │ 768-dim      │   │ Chat (Flash) │   │ Memory       │
│ OTC     │   │ Cosine       │   │              │   │              │
└─────────┘   └──────────────┘   └──────────────┘   └──────────────┘
```

**Data flow:**
1. User uploads a prescription image from the React UI.
2. FastAPI saves the file and forwards it to **Gemini Vision** for OCR.
3. The extracted JSON is run through a **fuzzy drug matcher** to correct typos.
4. Text chunks are embedded with `gemini-embedding-001` (768-dim) and stored in Pinecone.
5. Session metadata, user accounts, and chat history are persisted in MongoDB Atlas.
6. When the user chats, **LangGraph** orchestrates: retrieve from Pinecone → ground the answer → call Gemini Flash → save to memory.

---

## 3. Features

### 3.1 Authentication
- Username + password registration with **bcrypt password hashing**.
- Login session stored client-side in React Context.
- Implemented in `src/auth.py` and `frontend/src/context/AuthContext.jsx`.

### 3.2 Prescription Upload & Vision Extraction
- Drag-and-drop "Neural Upload Zone" UI.
- Backend preprocessing pipeline: grayscale, deblur, contrast enhancement (Pillow).
- Gemini Vision returns structured JSON: `{date, medicines:[{name, quantity, timing, frequency, duration}], notes, clinical_summary}`.

### 3.3 Guardian Safety Shield
- **DDI Check**: cross-references active medications for known interactions.
- **Generic Finder**: suggests cheaper bioequivalent alternatives.
- **Food/Diet Warnings**: lists what to avoid for each drug.
- **Lifestyle Tips**: hydration, sleep, side-effect tracking.

### 3.4 OTC (Over-The-Counter) Safety
- Pre-loaded knowledge base of 41 common OTC medicines (paracetamol, ibuprofen, antacids, etc.).
- Vector search over Pinecone namespace `otc_medicines`.
- LLM-driven cross-check: *"Is it safe to take Crocin with my current prescription?"*

### 3.5 Conversational RAG Chat
- LangGraph state machine: retrieve → reason → respond.
- Multi-language support (response language switcher).
- Chat history persisted per session.

### 3.6 Patient Tools
- **PDF Export** of cleaned prescription (jsPDF).
- **QR Handshake** — share prescription text instantly with pharmacist.
- **Dosage Timeline** — 24-hour visual breakdown of intake schedule.
- **Browser Notifications** for dose reminders.

---

## 4. Database Schema

### 4.1 MongoDB Atlas (`prescription_db`)

#### Collection: `users`
| Field | Type | Description |
|-------|------|-------------|
| `_id` | ObjectId | MongoDB auto-id |
| `username` | string (unique) | Login identifier |
| `password_hash` | string | bcrypt hash |
| `created_at` | Date | Account creation timestamp |

#### Collection: `sessions`
| Field | Type | Description |
|-------|------|-------------|
| `session_id` | UUID string | Unique session identifier |
| `user_id` | string | FK → users.username |
| `prescription_id` | UUID string | FK → Pinecone vector group |
| `title` | string | e.g. "Medications: Paracetamol, Amoxicillin..." |
| `filename` | string | Original uploaded filename |
| `details` | string | Human-readable summary |
| `extracted_data` | object | Full JSON from Gemini Vision |
| `summary` | string | Optional rolling summary |
| `created_at` | Date | |
| `last_active` | Date | |

#### Collection: `messages`
| Field | Type | Description |
|-------|------|-------------|
| `session_id` | string | FK → sessions.session_id |
| `role` | enum | `user` / `assistant` |
| `content` | string | Message body |
| `timestamp` | Date | |

#### Collection: `otc_results` (cached LLM analyses)
| Field | Type | Description |
|-------|------|-------------|
| `session_id` | string | FK → sessions.session_id |
| `result` | object | Structured safety report |
| `timestamp` | Date | |

### 4.2 Pinecone Vector Database

| Property | Value |
|----------|-------|
| Index name | `prescription-index` |
| Dimension | 768 |
| Metric | cosine |
| Cloud / Region | AWS / `us-east-1` |
| Embedding model | `models/gemini-embedding-001` (truncated to 768-dim) |

**Namespaces:**
- *(default)* — per-prescription text chunks, filtered by `prescription_id`.
- `otc_medicines` — 41 OTC drug descriptions for safety search.

---

## 5. API Documentation

Base URL: `http://localhost:8000`

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `POST` | `/api/auth/register` | Create a new user account |
| `POST` | `/api/auth/login` | Authenticate and start a session |
| `GET`  | `/api/prescriptions/list?username=` | List all prescriptions for a user |
| `POST` | `/api/prescriptions/upload` | Upload image, extract data, store in Pinecone & Mongo |
| `POST` | `/api/prescriptions/guardian` | Run DDI / food / generics analysis |
| `GET`  | `/api/sessions/{prescription_id}?username=` | Fetch / create chat session |
| `GET`  | `/api/chat/history/{session_id}` | Load chat history |
| `POST` | `/api/chat` | Send a question, run LangGraph RAG |
| `GET`  | `/api/otc/list` | Get the 41-item OTC catalogue |
| `GET`  | `/api/otc/search?q=` | Semantic search over OTC database |
| `POST` | `/api/otc/check` | LLM-driven interaction check (cached) |
| `GET`  | `/api/otc/result/{session_id}` | Retrieve cached OTC result |
| `GET`  | `/api/health` | Service health probe |

### Sample Request — Register

```http
POST /api/auth/register
Content-Type: application/json

{ "username": "deepali", "password": "Strong123!" }
```

```json
200 OK
{ "success": true, "message": "User registered successfully." }
```

### Sample Request — Chat

```http
POST /api/chat
Content-Type: application/json

{
  "question": "Can I drink coffee while taking this medicine?",
  "prescription_id": "f4a1b...c8",
  "session_id": "9b2e...11",
  "language": "English"
}
```

```json
200 OK
{ "answer": "Caffeine may reduce the absorption of..." }
```

---

## 6. UI Screenshots

### 6.1 Login Page (Live capture from running app)
![Login Page](report_assets/login.png)

### 6.2 Dashboard
*(To be inserted — log in to the app and capture)*

### 6.3 Prescription Upload View
*(To be inserted — capture after uploading a sample prescription)*

### 6.4 Chat / Guardian Analysis
*(To be inserted)*

### 6.5 OTC List
*(To be inserted)*

> **How to capture additional screenshots:** With both servers running, open `http://localhost:5173/` in your browser, take screenshots with `Win + Shift + S`, and place them in the `report_assets/` folder.

---

## 7. AI Usage Report

### 7.1 Tools Used
- **Cursor IDE** with **Claude Opus 4.7** as the primary AI pair-programmer.
- **Google Gemini 2.5 Flash** as the runtime LLM inside the application itself.
- **`gemini-embedding-001`** for vector embeddings.

### 7.2 Example Prompts I Used in Cursor

| # | Prompt | What the AI Did |
|---|--------|-----------------|
| 1 | *"Run this project"* | Inspected `package.json`, `requirements.txt`, `server.py`; created a Python venv; installed deps; started both servers; ran a health probe. |
| 2 | *"For all these 3 APIs, what websites do I have to visit?"* | Listed Google AI Studio, Pinecone Console, MongoDB Atlas with step-by-step signup instructions. |
| 3 | *"Here are my Atlas API keys, now go and configure everything yourself"* | Drove the Atlas Admin API end-to-end: listed orgs/projects, created a database user, added IP allowlist, fetched the SRV connection string, wrote `.env`. |
| 4 | *"Database not available. Please check your MONGO_URI"* | Diagnosed an orphan worker process bound to the same port as the new backend, killed it, verified login/register against Atlas. |

### 7.3 AI-Generated Code vs. Manual Code

| Component | Origin |
|-----------|--------|
| Original `src/extractor.py`, `vector_store.py`, `graph.py` (core pipeline) | Hand-written / starter project code |
| Atlas auto-provisioning (curl + JSON payloads) | AI-generated end-to-end |
| Embedding model migration (`text-embedding-004` → `gemini-embedding-001` with `output_dimensionality=768`) | AI diagnosed + applied the patch |
| Windows venv + dependency repair (`@rolldown/binding-win32-x64-msvc`) | AI-generated commands |
| `.env` file structure | AI-generated |
| Frontend React components | Pre-existing in repo |

### 7.4 Issues Faced (and How AI Helped)

1. **Global Python install failed on Windows** with a `WinError 2` while writing `filetype.exe.deleteme`.
   → AI suggested switching to a project-local `.venv`. Resolved.

2. **Vite dev server crashed** with *"Cannot find module `@rolldown/binding-win32-x64-msvc`"*.
   → AI installed the missing optional native binding with `npm install --no-save`.

3. **PowerShell does not support `&&`** for command chaining.
   → AI rewrote chained commands using `;` and `if ($LASTEXITCODE)` guards.

4. **MongoDB MSI install hung** because the shell was not elevated (Medium Mandatory Level).
   → AI explained the UAC limitation honestly and switched to MongoDB Atlas via Admin API.

5. **Atlas API key had read-only permissions** (`GROUP_READ_ONLY`).
   → AI guided me to elevate the key to `Organization Owner` in the UI, then automated the rest.

6. **Gemini `text-embedding-004` returned 404** — the model has been renamed.
   → AI queried `https://generativelanguage.googleapis.com/v1beta/models` to find `gemini-embedding-001`, patched `vector_store.py`, and used `output_dimensionality=768` to keep the existing Pinecone index compatible.

7. **Two backend processes bound to port 8000** (orphan from a previous launch).
   → AI traced parent/child PIDs with `Get-CimInstance Win32_Process`, killed the zombie, confirmed register/login worked end-to-end against Atlas.

### 7.5 Reflection

**Did AI help?** Significantly. Tasks that would have taken hours of documentation reading (the Atlas Admin API, the embedding model migration, debugging Windows port-binding) were reduced to minutes. AI was best at cross-cutting work that required reading log output, hitting REST APIs, and editing source files in a single coordinated step.

**What I learned:**
- How to provision cloud infrastructure (MongoDB Atlas) entirely through a REST API rather than the UI.
- The mechanics of vector embeddings, dimensionality, and why an embedding model upgrade can break a vector index.
- LangGraph's state-machine model for building RAG pipelines vs. naive single-shot LLM calls.
- bcrypt + Mongo for authentication, FastAPI + Pydantic for typed REST endpoints.
- The importance of process hygiene on Windows — orphaned child processes can silently break the system long after the parent is gone.
- That AI is a force multiplier but **never** a substitute for understanding the problem: every fix had to be verified by reading actual log output and HTTP responses.

**What AI could not do:**
- Sign me up to a third-party service (no browser automation).
- Elevate permissions on Windows (UAC must be approved by a human).
- Replace the need to read the actual error output — the user (or I) had to feed log lines back in for diagnosis.

---

*End of Report*
