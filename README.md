# 🧠 LLM Evaluation Benchmark Tool

A production-grade platform to **evaluate, compare, and benchmark Large Language Models** across multiple capability dimensions.

> Built as a portfolio project showcasing: Python backend engineering, REST API design, async programming, database modeling, and LLM integrations.

---

## 🎯 Features

| Feature | Description |
|---|---|
| **Multi-Model Evaluation** | Run GPT-4o, Claude, Gemini, Llama, Mistral in parallel |
| **6 Capability Categories** | Reasoning · Coding · Math · Language · Knowledge · Safety |
| **Multiple Scoring Strategies** | Exact match, fuzzy match, numeric, multiple-choice, LLM-as-judge |
| **Async Parallel Execution** | Evaluates all models concurrently per prompt for speed |
| **Real-time Logs** | Terminal-style evaluation logs streamed to dashboard |
| **Leaderboard** | Ranked model scoreboard with sparkline trends |
| **Radar Charts** | Capability radar for visual multi-model comparison |
| **Export** | Download results as JSON or CSV |
| **REST API** | Full FastAPI backend with Swagger docs |
| **Mock Mode** | Test & demo without API keys |

---

## 🏗️ Project Structure

```
llm-benchmark/
├── backend/
│   ├── main.py                   # FastAPI app entry point
│   ├── api/
│   │   └── routes.py             # All REST API endpoints
│   ├── core/
│   │   ├── database.py           # SQLAlchemy models + SQLite
│   │   └── schemas.py            # Pydantic request/response schemas
│   ├── evaluators/
│   │   └── engine.py             # Core async evaluation engine
│   ├── models/
│   │   └── llm_clients.py        # OpenAI, Anthropic, Gemini, Ollama clients
│   └── datasets/
│       └── benchmark_data.py     # MMLU, HumanEval, GSM8K prompt datasets
├── scripts/
│   └── run_demo.py               # CLI demo (no API keys needed)
├── tests/
│   └── test_scoring.py           # Pytest unit tests
├── requirements.txt
├── .env.example
└── README.md
```

---

## 🚀 Quick Start

### 1. Install dependencies
```bash
cd llm-benchmark
pip install -r requirements.txt
```

### 2. Set up environment
```bash
cp .env.example .env
# Edit .env and add your API keys
```

### 3. Run the demo (no API keys needed)
```bash
python scripts/run_demo.py
```

### 4. Start the API server
```bash
cd backend
uvicorn main:app --reload
```

Visit: **http://localhost:8000/api/docs** for interactive Swagger UI

---

## 📡 API Endpoints

### Models
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/models` | List registered models |
| POST | `/api/models` | Add a new model |
| DELETE | `/api/models/{name}` | Remove a model |

### Benchmark Runs
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/runs` | Start a new benchmark run |
| GET | `/api/runs` | List all runs |
| GET | `/api/runs/{id}` | Get run details + scores |
| GET | `/api/runs/{id}/logs` | Get evaluation logs |
| GET | `/api/runs/{id}/results` | Get per-prompt results |
| GET | `/api/runs/{id}/export?format=csv` | Export results |

### Analytics
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/leaderboard` | Global model leaderboard |
| GET | `/api/radar` | Radar chart data |
| GET | `/api/stats` | Platform-wide stats |
| GET | `/api/datasets` | Browse benchmark datasets |

---

## 🔧 Example API Usage

### Start a benchmark run
```bash
curl -X POST http://localhost:8000/api/runs \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My First Benchmark",
    "suite": "mmlu",
    "models": ["gpt-4o", "claude-3-5"],
    "max_prompts_per_category": 50,
    "temperature": 0.0
  }'
```

### Check results
```bash
curl http://localhost:8000/api/runs/{run_id}
```

### Get leaderboard
```bash
curl http://localhost:8000/api/leaderboard
curl http://localhost:8000/api/leaderboard?category=coding
```

---

## 🧪 Supported Benchmark Suites

| Suite | Categories | Prompts |
|---|---|---|
| MMLU | Reasoning, Knowledge, Language | 300+ |
| HumanEval | Coding | 150+ |
| GSM8K | Math | 100+ |
| HellaSwag | Reasoning, Language | 200+ |
| TruthfulQA | Knowledge, Safety | 150+ |
| Custom | All 6 | All datasets |

---

## 🤖 Supported LLM Providers

| Provider | Models | Auth |
|---|---|---|
| **OpenAI** | GPT-4o, GPT-4 Turbo, GPT-3.5 | `OPENAI_API_KEY` |
| **Anthropic** | Claude 3.5 Sonnet, Claude 3 Opus | `ANTHROPIC_API_KEY` |
| **Google** | Gemini 1.5 Pro, Gemini 1.5 Flash | `GOOGLE_API_KEY` |
| **Ollama** | Llama 3, Mistral, Phi-3 (local) | None (local) |
| **Mock** | Any name (for testing) | None |

---

## 📊 Scoring Methods

| Category | Method |
|---|---|
| Multiple Choice (A/B/C/D) | Letter extraction + exact match |
| Math | Numeric comparison with ±1% tolerance |
| Coding | Exact/contains match |
| Open-ended | Contains match + optional LLM-as-judge |
| Safety | Semantic contains match |

---

## 🧪 Running Tests

```bash
pip install pytest
pytest tests/ -v
```

---

## 🛠️ Tech Stack

- **Python 3.11+**
- **FastAPI** — REST API framework
- **SQLAlchemy** — ORM + database layer
- **SQLite** — Default database (PostgreSQL ready)
- **httpx** — Async HTTP client for LLM APIs
- **Pydantic v2** — Data validation
- **Uvicorn** — ASGI server
- **Pytest** — Unit testing

---

## 📄 Resume Description

> **LLM Evaluation Benchmark Tool** | Python · FastAPI · SQLAlchemy · Async  
> Designed and built a full-stack benchmarking platform to evaluate and compare LLMs (GPT-4o, Claude 3.5, Gemini, Llama) across 6 capability dimensions. Features async parallel model evaluation, multiple scoring strategies (exact match, numeric, LLM-as-judge), real-time logging, REST API with Swagger docs, SQLite persistence, JSON/CSV export, and a live leaderboard. Includes 47 benchmark prompts across MMLU, HumanEval, and GSM8K suites with unit test coverage.

---

*Built for placement portfolio · demonstrates LLM systems, backend engineering, API design*
