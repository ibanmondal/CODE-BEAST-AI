<div align="center">
  <h1>⚡ CodeBeast AI</h1>
  <p><strong>AI code review for GitHub repositories</strong></p>
  <p>Audit a codebase, compare two projects, or rank a whole cohort.<br>Six agents review security, architecture, performance, tests, databases, and originality.</p>
  <p>
    <a href="https://code-beast-ai-mu.vercel.app/"><img src="https://img.shields.io/badge/Launch_CodeBeast_AI-0369A1?style=for-the-badge" alt="Launch CodeBeast AI"></a>
    <a href="https://code-beast-ai-showcase-site-lm1u.vercel.app/"><img src="https://img.shields.io/badge/Project_Portfolio-172554?style=for-the-badge" alt="View project portfolio"></a>
  </p>
  <p>
    <a href="#performance-metrics">Performance</a> &nbsp;·&nbsp;
    <a href="#features">Features</a> &nbsp;·&nbsp;
    <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
    <a href="#quickstart">Quickstart</a> &nbsp;·&nbsp;
    <a href="#api-reference">API</a> &nbsp;·&nbsp;
    <a href="#verification">Tests</a>
  </p>
</div>

---

| [Review a repository](https://code-beast-ai-mu.vercel.app/analysis) | [Compare two projects](https://code-beast-ai-mu.vercel.app/duel) | [Evaluate a cohort](https://code-beast-ai-mu.vercel.app/upload) |
| :--- | :--- | :--- |
| Paste a GitHub URL to get a scored report with findings and suggested fixes. | Compare scores across six dimensions and see where the projects differ. | Upload a CSV, follow each job, and explore the [leaderboard](https://code-beast-ai-mu.vercel.app/leaderboard). |

## Performance metrics

### Local benchmark

The [context builder](backend/app/services/context_builder.py) prepared a directory tree and a 25-file snippet index in **15.8 ms** on the median run. This measures local preparation only. Cloning, queue time, and AI inference happen separately.

| Workload | Timed runs | Median | 95th percentile |
| :--- | ---: | ---: | ---: |
| `backend/app` · 28 Python files | 50 | **15.8 ms** | **17.4 ms** |

<details>
<summary>Reproduce the benchmark with Python 3.11</summary>

Measured on Windows with Python 3.11.9 and an AMD Ryzen 5 4600H. Run from the repository root. The first run warms the filesystem cache. Each subsequent run writes a fresh index in a temporary copy of the source tree.

```python
import json, statistics, tempfile, time
from pathlib import Path
from shutil import copytree, ignore_patterns
from backend.app.services.context_builder import ContextBuilder

with tempfile.TemporaryDirectory() as tmp:
    root = copytree("backend/app", Path(tmp) / "app", ignore=ignore_patterns("__pycache__"))
    times = []
    for _ in range(51):
        start = time.perf_counter()
        result = ContextBuilder(str(root)).build_context()
        times.append((time.perf_counter() - start) * 1000)
        index = Path(result["faiss_index_path"])
        assert len(json.loads(index.read_text())) == 25
        index.unlink()
    runs = sorted(times[1:])
    print(statistics.median(runs), runs[47])
```

</details>

### Evaluation history

The [October 18–19, 2026 snapshot](codebeast.db) contains **332 jobs** across **114 distinct repository URLs** after excluding five demo records. Of those jobs, **176 completed (53.0%)** and **156 failed**.

| Job type | Completed / submitted | Completion rate | Median elapsed | 95th percentile |
| :--- | ---: | ---: | ---: | ---: |
| Individual | 68 / 125 | 54.4% | 10m 06s | 27m 37s |
| Batch item | 108 / 207 | 52.2% | 1h 02m 23s | 1h 50m 28s |
| **All jobs** | **176 / 332** | **53.0%** | **27m 02s** | **1h 47m 24s** |

Elapsed time includes queueing. Half of completed individual jobs finished within about 10 minutes. For completed batch items, the median was just over an hour.

<details>
<summary>How to interpret the results</summary>

- The counts come from `analysis_jobs` in the bundled SQLite database. The [demo data script](backend/seed_real_data.py) uses IDs starting with `job-`, so those records are excluded.
- A job with a non-null `batch_id` counts as one batch item. Multiple submissions of the same URL count as separate jobs.
- Timings use `completed_at - created_at` for completed jobs only. The 95th percentile uses the nearest rank. These historical results can differ from the current deployment.

</details>

## Features

| Review area | What the report covers |
| :--- | :--- |
| **Security** | Vulnerability categories, affected code, and suggested patches |
| **Architecture** | Module boundaries, dependencies, and separation of concerns |
| **Performance** | Algorithmic complexity, blocking operations, and caching |
| **Testing** | Assertions, test frameworks, and continuous integration |
| **Database** | Schema design, indexing, and query patterns |
| **Originality** | Similarity to known templates and potential code duplication |

<details>
<summary><strong>Explore scoring, live progress, batch processing, and reports</strong></summary>

### ConsJudge: Dual-Pass Inter-Judge Consensus
Single LLM passes often suffer from hallucinated variance and prompt sensitivity. CodeBeast AI deploys **ConsJudge**, a dual-pass supervisor system:
- Runs independent evaluation passes across different high-capacity foundation models (Groq Llama 3.3 70B & NaraRouter Claude/GPT-4o).
- Calculates the inter-judge variance margin ($\pm \text{points}$) and statistical agreement.
- Issues certified **ConsJudge Verified Confidence Badges**:
  - `HIGH_CONFIDENCE` (variance $\le 2.0$ points)
  - `MODERATE_CONFIDENCE` (variance $\le 4.0$ points)
  - `LOW_CONFIDENCE` (re-evaluation recommendation)

### Live progress over WebSockets
- Replaced synthetic mock client timers with live bidirectional WebSockets (`/ws/evaluate/{task_id}` and `/ws/live`).
- Streams real task state changes, AST clone scan progress, agent execution thoughts, and ConsJudge consensus events directly from the Celery worker pool to the frontend.

### Batch processing in groups of five (`POST /api/v1/evaluate/bulk`)
- **Controlled 5-Repo Windowing**: Ingests batches of any size (from 5 to 500+ repositories) and slices them into sequential chunks of 5.
- **Zero Resource Contention**: Evaluates each repository one-by-one within the active window. This eliminates git workspace lock contention, prevents out-of-memory crashes, and respects LLM rate limits.
- **Real-Time Step Tracker UI**: The `/upload` interface displays an interactive 5-slot pipeline tracker showing live progress (`Waiting`, `Analyzing AST & Agents...`, `Completed`) for each repository in the current window.
- **Batch State Persistence**: Tracks chunk progress (`current_chunk / total_chunks`) in the database (`BatchEvaluation`), broadcasting real-time WebSocket events (`BATCH_CHUNK_STARTED`, `BATCH_ITEM_EVALUATING`, `BATCH_ITEM_COMPLETED`, `BATCH_LEADERBOARD_SYNTHESIZING`, `BATCH_COMPLETED`).

### Autonomous Batch Leaderboard Agent (`BatchLeaderboardAgent`)
- **End-of-Batch AI Synthesis**: Once the final 5-repo window finishes, the specialized `BatchLeaderboardAgent` automatically activates.
- **Deep Comparative Analysis**: Gathers all evaluation metrics, security audits, architecture ratings, and originality scores across the entire batch cohort.
- **Honor Badges & Distinctions**:
  - 🏆 **Grand Champion**: Highest overall multi-agent score.
  - 🛡️ **Hardened Fortress**: Best security posture & zero critical CWEs.
  - 🏛️ **Architecture Vanguard**: Cleanest modular design & SOLID adherence.
  - 💎 **Originality Titan**: Highest CodeBERT AST originality & lowest clone vector.
  - 📈 **Most Improved / Resilient**: Best error handling & test coverage.
- **Cohort Intelligence**: Synthesizes an executive overview, systemic strengths, and critical areas for cohort growth.
- **Dual-Layer Architecture**: Powered by Groq LLMs with an automated deterministic mathematical fallback engine, guaranteeing reliable rankings even during API provider outages.

### Dynamic Submitter & Organization Mapping
- Automatically extracts the real GitHub organization or developer username (`https://github.com/:owner/:repo`) directly from the repository target.
- Associates proper team names dynamically across batch uploads, leaderboards, and reports rather than using static hardcoded placeholders.

### Downloadable reports
- Generates structured, readable executive summaries formatted in clean bullet points for strengths, security alerts, and architectural weaknesses.
- Provides downloadable JSON & Markdown audit reports ready for hackathon judges and technical recruiters.

### Repo Duel: Head-to-Head Architectural Comparison
- Compare two candidate or student repositories side-by-side.
- Renders 6-dimensional radar charts, metric deltas, and automated tie-breaking with ConsJudge synthesis.

### Dual-View Leaderboard Experience (`/leaderboard`)
- **Global Standings**: Persistent all-time leaderboard showing all evaluated repositories with filtering, search, and ConsJudge confidence filters.
- **AI Batch Cohort Standings**: Dedicated view powered directly by the `BatchLeaderboardAgent`, rendering honor badge trophy cards, AI executive commentary, and comparative cohort standings.

</details>

---

## 🔬 Research-Backed Advancements

| # | Research Foundation | Problem Solved | Implementation in CodeBeast AI |
|---|---|---|---|
| **1** | **ConsJudge: Multi-Pass Consensus** (*LLM-as-a-Judge Consistency*) | Unverified, hallucinated single-pass scores | Runs dual concurrent supervisor passes (NaraRouter Agnes + Groq Llama 3.3). Computes variance margin ($\pm \text{points}$) and issues a certified **ConsJudge Verified Confidence Badge** (High / Moderate / Low). |
| **2** | **ASTNN & CodeBERT Neural Embeddings** (*Semantic Clone Detection*) | Fragile commit heuristics that fail on copy-paste code | Extracts Tree-Sitter normalized AST syntax trees and computes CodeBERT semantic embeddings with FAISS vector similarity to calculate a true **Originality Score (0-100)** and detect template clones. |
| **3** | **AutoReview: 3-Stage Pipeline** (*ACM FSE 2025: Detect → Locate → Repair*) | Shallow, single-pass security reviews with no actionable fixes | **Detect**: Classifies CWE taxonomy (CWE-89, CWE-798, CWE-78).<br>**Locate**: Pinpoints exact file coordinates and exploit vectors.<br>**Repair**: Generates unified git diffs and defensive test guidance. |

---

## Architecture

```mermaid
graph TD
    A["GitHub Repository URL / CSV Cohort"] -->|Atomic Ingest| B["FastAPI Backend (Port 8000)"]
    B -->|Slice into Windows of 5| BO["Batch Pipeline Orchestrator<br/>(Sequential 5-at-a-Time Execution)"]
    
    BO -->|Single-Repo Dispatch| R[("Task Worker & Git Pipeline")]
    
    R -->|Worker Clones & Parses| C["Tree-Sitter AST & CodeBERT Vectorizer"]
    C -->|Extract Grammar & Embeddings| FAISS[("FAISS Originality & Clone Corpus")]
    
    R --> D{"LangGraph 6-Agent Concurrent Dispatcher"}
    
    D -->|Security Review| A1["AutoReview Security Agent<br/>Detect → Locate → Repair"]
    D -->|Architecture Review| A2["Architecture Agent<br/>SOLID & Modularity"]
    D -->|Performance Review| A3["Performance Agent<br/>Complexity & Caching"]
    D -->|Quality & CI/CD| A4["Testing Agent<br/>Assertion Density & Safety"]
    D -->|Database Review| A5["Database Agent<br/>Schema & Index Normalization"]
    D -->|Neural Vector Search| A6["Similarity Agent<br/>AST Semantic Clone Check"]
    
    A1 --> CJ{"ConsJudge Dual-Pass Supervisor"}
    A2 --> CJ
    A3 --> CJ
    A4 --> CJ
    A5 --> CJ
    A6 --> CJ
    
    CJ -->|Pass 1: Groq Llama 3.3 70B| P1["Evaluation Pass 1"]
    CJ -->|Pass 2: NaraRouter OpenRouter| P2["Evaluation Pass 2"]
    
    P1 --> VC["Variance & Consensus Computation"]
    P2 --> VC
    
    VC -->|Synthesize & Verify| REP["Executive ConsJudge Report<br/>Score + Confidence Badge + AutoReview Patches"]
    
    REP --> DB[("SQLite / PostgreSQL Database")]
    REP -->|Live Step Telemetry| WS["/ws/evaluate/{task_id} & /ws/live"]
    
    REP -.->|Window & Batch Complete| BLA{"BatchLeaderboardAgent<br/>AI Cohort Synthesizer"}
    BLA -->|Award Badges & Relative Rankings| LBREP["Curated Cohort Leaderboard Report<br/>Trophies + Executive Summary + Grades"]
    LBREP --> DB
    LBREP -->|Broadcast BATCH_COMPLETED| WS
    
    WS --> UI["Next.js 14 Enterprise Liquid Dashboard (Port 3000)<br/>• 5-Slot Window Visualizer<br/>• AI Leaderboard Showcase (/upload)<br/>• Dual Standings Leaderboard (/leaderboard)"]

    style A fill:#08132B,stroke:#89CFF0,stroke-width:2px,color:#fff
    style B fill:#0B1E40,stroke:#89CFF0,stroke-width:2px,color:#fff
    style BO fill:#0E3A53,stroke:#06B6D4,stroke-width:2px,color:#fff
    style R fill:#1B254B,stroke:#F43F5E,stroke-width:2px,color:#fff
    style CJ fill:#1E3A8A,stroke:#60A5FA,stroke-width:2px,color:#fff
    style BLA fill:#4A3205,stroke:#EAB308,stroke-width:2px,color:#fff
    style LBREP fill:#362604,stroke:#FACC15,stroke-width:2px,color:#fff
    style UI fill:#030816,stroke:#10B981,stroke-width:2px,color:#fff
```

---

## 🧠 Model & Inference Stack

CodeBeast AI is powered by high-throughput foundation models through optimized provider routing:

- **Groq Cloud API**:
  - Primary Model: `llama-3.3-70b-versatile` for security, architecture, and synthesis.
  - Fast Model: `llama-3.1-8b-instant`.
  - Multi-key failover with automatic rotation across `GROQ_FALLBACK_KEYS`.
- **NaraRouter (OpenRouter-Compatible Gateway)**:
  - Multi-model supervisor pass and cross-provider consensus verification.
  - Fallback models: Claude 3.5 Sonnet, GPT-4o, and Llama 3.3.
- **Local Neural Embeddings**:
  - Sentence-Transformers `all-MiniLM-L6-v2` & CodeBERT embeddings for offline AST semantic clone detection without cloud egress.

---

## Quickstart

### Option A: One-Click Runner (Windows PowerShell / Batch)

Launch the entire stack (FastAPI backend, Celery worker with 4 threads, and Next.js frontend) with one command:

```powershell
# Windows PowerShell
.\run_all.ps1

# Or Windows Command Prompt / Batch
run_all.bat
```

Services will be online at:
* **Frontend Dashboard:** [http://localhost:3000](http://localhost:3000)
* **Bulk Ingestion (CSV):** [http://localhost:3000/upload](http://localhost:3000/upload)
* **Live Agent Monitor:** [http://localhost:3000/live](http://localhost:3000/live)
* **Backend OpenAPI Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)

---

### Option B: Docker Compose (Production & Cloud)

Run the full multi-container production stack (PostgreSQL 15, Redis 7, FastAPI Backend, Celery Distributed Worker, and Next.js 16 Edge UI):

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

#### ⚡ 1-Click AWS EC2 / Lightsail Deployment
On any Ubuntu 22.04 / 24.04 server (including AWS 12-month Free Tier `t2.micro` / `t3.micro`):
```bash
curl -fsSL https://raw.githubusercontent.com/ibanmondal/CODE-BEAST-AI/main/deploy_aws.sh | bash
```

#### ☁️ 1-Click Serverless Cloud (Render + Vercel)
- **Backend, Celery & DB:** Connect repo to [Render.com](https://render.com) $\rightarrow$ New Blueprint $\rightarrow$ select [`render.yaml`](./render.yaml).
- **Frontend:** Connect repo to [Vercel](https://vercel.com) $\rightarrow$ Root Directory: `frontend`, set `NEXT_PUBLIC_API_URL`.

---

### Option C: Manual Setup

#### 1. Configure Environment Variables
Copy the template in `backend/.env.example` to `backend/.env`:
```bash
cp backend/.env.example backend/.env
```
Fill in:
- `GITHUB_TOKEN`: Your GitHub Personal Access Token (for cloning and AST analysis).
- `GROQ_API_KEY`: Primary Groq API Key.
- `NARAROUTER_API_KEY`: NaraRouter / OpenRouter API Key.

#### 2. Start Backend & Celery Worker
```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# Linux/macOS
# source venv/bin/activate

pip install -r requirements.txt

# Start FastAPI server
uvicorn main:app --reload --reload-dir app --reload-exclude worker_repos --port 8000

# Start Celery Worker (in a separate terminal)
celery -A app.worker worker --loglevel=info -P threads -c 4
```

#### 3. Start Frontend
```bash
cd frontend
npm install
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

---

## API reference

> **Method legend:** 🟢 POST · 🔵 GET · 🟣 WebSocket

| Method | Endpoint | Description |
|---|---|---|
| <strong>🟢 POST</strong> | `/api/v1/evaluate/` | Enqueues a single repository for evaluation (`repo_url`, `team_name`). |
| <strong>🟢 POST</strong> | `/api/v1/evaluate/bulk` | Dispatches cohort batch pipeline; automatically chunks into 5-at-a-time sequential execution. |
| <strong>🔵 GET</strong> | `/api/v1/evaluate/batch/{batch_id}` | Returns current batch progress, active chunk index, total chunks, and status. |
| <strong>🔵 GET</strong> | `/api/v1/evaluate/batch/latest/report` | Retrieves the latest AI-generated cohort leaderboard report synthesized by `BatchLeaderboardAgent`. |
| <strong>🔵 GET</strong> | `/api/v1/stats/batch-leaderboard` | Returns current AI Batch Cohort Standings, honor badges, and comparative evaluations. |
| <strong>🔵 GET</strong> | `/api/v1/evaluate/{task_id}/status` | Polls live evaluation state, active agent node, and completion percentage. |
| <strong>🟣 WS</strong> | `/ws/evaluate/{task_id}` | Real-time WebSocket stream delivering live agent thoughts, AST status, and scores. |
| <strong>🟣 WS</strong> | `/ws/live` | Global WebSocket broadcasting all active jobs, batch chunk transitions, and leaderboard synthesis events. |
| <strong>🔵 GET</strong> | `/api/v1/stats/history` | Returns paginated evaluation records, consensus scores, and active queue jobs. |
| <strong>🔵 GET</strong> | `/api/v1/duel/?repo1=...&repo2=...` | Computes head-to-head metric comparison between two audited repositories. |

---

## Verification

Run our comprehensive verification suite to test the multi-agent system, 5-repo pipeline, and research foundations:

```powershell
cd backend
venv\Scripts\activate

# 1. Test ConsJudge Multi-Pass Inter-Judge Consistency & Variance
python test_judge_consistency.py

# 2. Test 6-Agent LangGraph Pipeline with AST/CodeBERT Similarity
python test_similarity_pipeline.py

# 3. Test AutoReview 3-Stage Security Pipeline (Detect -> Locate -> Repair)
python test_autoreview_security.py

# 4. Test 5-at-a-Time Batch Pipeline & BatchLeaderboardAgent Cohort Synthesis
python test_batch_pipeline.py
```

---

## 💻 Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS, Lucide React, Framer Motion primitives, Custom Liquid Glass UI Tokens.
- **Backend**: FastAPI, Python 3.11+, Pydantic v2, SQLAlchemy, SQLite / PostgreSQL.
- **Task Orchestration**: Celery 5.x, Redis 7.x, LangGraph, Tree-Sitter AST parser.
- **AI / LLMs**: Groq Cloud (Llama 3.3 70B, Llama 3.1 8B), NaraRouter / OpenRouter (Claude 3.5 Sonnet, GPT-4o), Sentence-Transformers, FAISS.

---

## 🛡️ License & Acknowledgments

Built for software engineering audits, hackathon cohort judging, and automated technical evaluations. Grounded in peer-reviewed software engineering research:
- *ACM FSE 2025: AutoReview: Automated Code Review via Detect-Locate-Repair*
- *ConsJudge 2025: Inter-Judge Variance & Multi-Pass LLM Evaluation*
- *ASTNN: A Novel Neural Source Code Representation for AST Clones*


----------------------------------------------------------------------------------------------------------------------------------------

## 🛠️ Troubleshooting

Here are some common issues and their possible solutions when running CodeBeast AI locally.

| Problem | Possible solution |
|---|---|
| Backend fails to start | Check Python version and install dependencies using `pip install -r requirements.txt`. |
| Frontend does not start | Run `npm install` inside the `frontend` directory. |
| Environment variables missing | Check that `backend/.env` is configured with the required API keys. |
| Redis connection error | Ensure Redis is running and accessible. |
| Celery worker not starting | Activate the backend virtual environment and check the Celery configuration. |
| API is not responding | Check that the FastAPI server is running on port `8000`. |
| Frontend cannot connect to backend | Verify the API URL configuration and backend availability. |

### Troubleshooting workflow

```mermaid
flowchart TD
    A["Application Issue"] --> B{"Which component?"}
    B --> C["Frontend"]
    B --> D["Backend"]
    B --> E["Worker / Redis"]
    C --> F["Check npm install and frontend configuration"]
    D --> G["Check Python, dependencies and .env"]
    E --> H["Check Redis and Celery configuration"]
    F --> I["Restart and test"]
    G --> I
    H --> I
    I --> J["Verify application"]
```

---

## 🤝 Contribution Guide

We welcome contributions that improve CodeBeast AI, including documentation improvements, bug fixes, feature enhancements, and testing.

### How to contribute

1. Fork the repository.
2. Clone your fork.
3. Create a new branch.
4. Make your changes.
5. Test your changes.
6. Commit and push your changes.
7. Open a Pull Request.

### Contribution workflow

```mermaid
flowchart TD
    A["Original Repository"] --> B["Fork Repository"]
    B --> C["Clone Your Fork"]
    C --> D["Create Feature Branch"]
    D --> E["Make Changes"]
    E --> F["Test Changes"]
    F --> G["Commit Changes"]
    G --> H["Push Branch"]
    H --> I["Create Pull Request"]
    I --> J["Review and Merge"]
```

### Git commands

Replace `YOUR-USERNAME` with your GitHub username.

```bash
# Clone your fork
git clone https://github.com/YOUR-USERNAME/CODE-BEAST-AI.git

# Enter project directory
cd CODE-BEAST-AI

# Create a new branch
git checkout -b feature/your-contribution

# Check changed files
git status

# Stage your changes
git add .

# Commit your changes
git commit -m "Describe your contribution"

# Push your branch
git push origin feature/your-contribution
```

After pushing, open your fork on GitHub and create a Pull Request against the original repository.

### Contribution guidelines

- Keep changes focused and relevant.
- Follow the existing project structure.
- Write clear commit messages.
- Test changes before submitting.
- Update documentation when necessary.
- Avoid committing API keys, passwords, or `.env` files.
- Do not overwrite existing contributors' work.

---

## 🔌 API Usage Examples

CodeBeast AI provides REST API endpoints and WebSocket connections for repository evaluation and live progress monitoring.

**Base URL (local development):**

```text
http://localhost:8000
```

### 1. Submit a repository for evaluation

**Endpoint:** `POST /api/v1/evaluate/`

Example using cURL:

```bash
curl -X POST "http://localhost:8000/api/v1/evaluate/" \
  -H "Content-Type: application/json" \
  -d '{
    "repo_url": "https://github.com/owner/repository",
    "team_name": "Example Team"
  }'
```

### 2. Check evaluation status

**Endpoint:** `GET /api/v1/evaluate/{task_id}/status`

Replace `{task_id}` with the task ID returned when submitting an evaluation.

```bash
curl "http://localhost:8000/api/v1/evaluate/YOUR_TASK_ID/status"
```

### 3. Submit a bulk evaluation

**Endpoint:** `POST /api/v1/evaluate/bulk`

This endpoint supports cohort evaluation. Refer to the interactive API documentation for the exact request body and required fields.

### 4. Connect to live evaluation updates

**WebSocket endpoint:**

```text
ws://localhost:8000/ws/evaluate/{task_id}
```

For global live updates:

```text
ws://localhost:8000/ws/live
```

### 5. Explore the API documentation

Start the backend and visit:

```text
http://localhost:8000/docs
```

The Swagger UI provides the available endpoints, request schemas, parameters, and response information.

---

## ❓ Frequently Asked Questions (FAQ)

<details>
<summary><strong>1. What is CodeBeast AI?</strong></summary>

CodeBeast AI is an AI-powered code review platform that evaluates GitHub repositories across six areas: security, architecture, performance, testing, database design, and originality.

</details>

<details>
<summary><strong>2. Can I evaluate my own GitHub repository?</strong></summary>

Yes. You can submit a GitHub repository URL through the application for evaluation.

</details>

<details>
<summary><strong>3. Does CodeBeast AI support batch evaluation?</strong></summary>

Yes. It supports cohort evaluation through its bulk evaluation API and provides leaderboard functionality.

</details>

<details>
<summary><strong>4. Which technologies are used?</strong></summary>

The project uses Next.js, TypeScript, Tailwind CSS, FastAPI, Python, Celery, Redis, LangGraph, FAISS, and AI/LLM services.

</details>

<details>
<summary><strong>5. How can I monitor evaluation progress?</strong></summary>

The application uses WebSocket connections to provide live evaluation updates.

</details>

<details>
<summary><strong>6. Where can I find API documentation?</strong></summary>

Start the backend and open `http://localhost:8000/docs` to explore the Swagger API documentation.

</details>

<details>
<summary><strong>7. Can I contribute to CodeBeast AI?</strong></summary>

Yes. Fork the repository, create a branch, make your changes, and submit a Pull Request.

</details>

<details>
<summary><strong>8. Where can I report bugs or request features?</strong></summary>

You can report bugs, suggest improvements, or request features through the repository's GitHub Issues section.

</details>

---

