# AIRA — AI Research Assistant

Documents sit static while decisions wait on someone reading them; AIRA lets users upload PDF/DOCX files into an isolated session and ask questions, compare metrics across documents, and get recommendations — with answers grounded only in the uploaded sources.

مساعد بحث بالذكاء الاصطناعي يحلّل المستندات المرفوعة ويقارن بينها ويجيب من مصادرها فقط.

<img width="1860" height="936" alt="image" src="https://github.com/user-attachments/assets/9d734857-1743-41dd-9fdd-16f94ef11b52" />

Live Link : https://aira-front-three.vercel.app/
## Features

- **Document upload (PDF/DOCX only)** — drag & drop or browse, into a per-session workspace.
- **Size limits, enforced on client and server** — max 10MB per file and 10MB cumulative per session.
- **Session-scoped workspace** — each session gets a unique `sessionId` (kept in SessionStorage); files, index, and chat are keyed to that session.
- **Interactive document viewer** — "View File" / «عرض الملف» renders PDFs in a responsive modal via `iframe`; DOCX falls back to raw text.
- **Action chips** — one-click analytical queries:
  - **Summarize** — key findings, operational milestones, bottleneck points.
  - **Compare** — cross-document metrics variance in structured tables.
  - **Recommend** — short-, medium-, and long-term roadmap suggestions.
- **No-source, no-answer rule** — with no documents uploaded, AIRA only answers questions about its own identity; anything else gets "No source available to provide information." / «لا يوجد مصدر لأعطيك منه معلومة.»
- **Bilingual UI (AR/EN)** — English (LTR) and Arabic (RTL) switching on the fly.
- **Dark/light mode** and a responsive layout (drawer on mobile, `max-w-6xl` on desktop).

## Tech stack

### Frontend

- **Core:** React (Vite + TypeScript)
- **Styling:** Tailwind CSS v4 (custom `raspberry-plum` HSL palette, Outfit/Oxanium typography)
- **Icons:** Lucide React
- **Arabic typography:** Noto Kufi Arabic

### Backend

- **Core:** FastAPI (Python)
- **RAG pipeline stages:**
  - **Ingestion** — plain-text extraction with `pypdf` (PDF) and `python-docx` (DOCX).
  - **Retrieval** — semantic vector similarity search with Google Gemini Embeddings (`text-embedding-004`).
  - **Analysis** — context structuring before generation.
  - **Decision writing** — multi-turn responses streamed over SSE from Google Gemini models.
- **Storage:** in-memory database with session isolation, holding document metadata, vectors, chunks, and raw files.

## Technical decisions

Documented in the current design:

- **Grounded answers by construction** — the assistant refuses to answer from anything but the uploaded documents, instead of falling back to general model knowledge.
- **Hard size caps on both sides** — the 10MB per-file and per-session limits are enforced in the client and again on the server.
- **Session isolation instead of accounts** — workspaces are separated by `sessionId`; there is no user-account system.
- **Streaming responses (SSE)** — answers stream token-by-token rather than arriving as one block.
- **In-memory storage** — documents, vectors, and chunks live in process memory for the session's lifetime; nothing is persisted to a database.


## Repository structure

```text
AIRA/
├── apps/
│   ├── api/                        # FastAPI backend
│   │   ├── src/
│   │   │   ├── agents/             # Pipeline stages (ingestion, retrieval, analysis, decision writing)
│   │   │   ├── services/           # In-memory database & Gemini client
│   │   │   └── config.py
│   │   ├── main.py                 # Backend entry point (CORS, file serve/view/upload APIs)
│   │   └── requirements.txt
│   └── web/
│       └── AIRA/                   # React + Vite frontend
│           ├── src/
│           │   ├── components/     # UI components (Header, Sidebar, ChatWorkspace, PromptBar)
│           │   ├── constants/      # Localization strings (translations.ts)
│           │   ├── hooks/          # Hooks (useFileWorkspace, useAIEngine)
│           │   ├── App.tsx         # Orchestrator
│           │   ├── index.css       # Tailwind directives & font definitions
│           │   └── main.tsx
│           ├── index.html
│           ├── vite.config.ts
│           └── package.json
└── README.md
```

## Run locally

### 1) Backend API

```bash
git clone https://github.com/wesambadr72/AIRA.git
cd AIRA/apps/api
pip install -r requirements.txt
```

Set your environment variables (e.g. `GEMINI_API_KEY`), then start the server:

```bash
uvicorn main:app --reload
```

The API runs on `http://127.0.0.1:8000`.


### 2) Frontend

```bash
cd apps/web/AIRA
npm install
npm run dev
```

Open `http://localhost:5173/` in your browser.

## How to use

1. **Upload** PDF or DOCX files (under 10MB) in the sidebar.
2. **View** a document with the "View File" / «عرض الملف» button.
3. **Ask** custom questions in the prompt bar — with no files uploaded, AIRA only introduces itself and otherwise returns the no-source message.
4. **Use the action chips** (Summarize / Compare / Recommend) for instant structured analysis.
5. **Clear** the workspace by clicking the AIRA logo at the top-left.

## Limits

- **In-memory storage:** documents, vectors, and chat exist only for the session and only in server memory; restarting the backend loses them, and the design does not scale across multiple backend instances.
- **Format and size caps:** PDF/DOCX only, 10MB per file and per session.
- **Session isolation is workspace separation, not authentication:** anyone with a `sessionId` addresses that workspace; there are no user accounts or access controls.
- Answers depend on the Gemini API and on the quality of text extraction from the uploaded files.
