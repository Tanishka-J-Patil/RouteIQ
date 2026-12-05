<div align="center">

# 🚚 RouteIQ

### Multi-driver delivery route optimization with validated, reproducible results

Turn a depot, a list of stops and a fleet of drivers into **short, balanced, independently verified routes**, on a live map.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Ollama](https://img.shields.io/badge/Local%20LLM-Ollama-000000)
![OSRM](https://img.shields.io/badge/Routing-OSRM-5B8DEF)

</div>

---

## ✨ What is RouteIQ?

RouteIQ solves the **Vehicle Routing Problem (VRP)**: given one depot, many delivery stops and several drivers, decide which driver visits which stops, and in what order, so that **total fleet distance is as small as possible** while every driver gets a balanced workload.

It combines classical optimization heuristics with a **fair, reproducible benchmarking framework**, and an optional **local LLM** that proposes search strategies from a safe, fixed menu. The LLM never writes or runs code, and every result is independently checked.

<!-- Add a screenshot: save it as docs/images/route-plan.png, then delete this line and the closing arrow line below.
<p align="center"><img src="docs/images/route-plan.png" alt="RouteIQ route plan on a live map" width="85%"></p>
-->

## 🚀 Features

| | |
|---|---|
| 🗺️ **Live route planning** | Place a depot, generate or add stops, and see each driver's route on an interactive map |
| 🧠 **Classical heuristics** | Nearest Neighbor, Cheapest Insertion, Sweep, 2-Opt, Variable Neighborhood Descent (VND), Iterated Local Search (ILS) |
| 🛣️ **Real-road routing** | Road distances and geometry from OSRM, or an offline synthetic mode |
| ✅ **Independent validation** | Every solution is re-checked: each stop visited exactly once, depot at both ends, workload limits, cost recomputed |
| 📊 **Fair comparison** | Immutable problem definition with a SHA-256 fingerprint, so every method solves the identical problem |
| 🤖 **Optional local AI** | An Ollama model (`qwen3:1.7b`) selects strategy configurations; the trusted engine evaluates them |
| ⏱️ **Bounded search** | Operation and time budgets keep every request responsive and cancellable |

## 📈 Results

Hybrid VND, measured as mean fleet-distance saving on paired problem sets:

| Comparison | Development | Validation |
|---|---:|---:|
| VND vs **NN + 2-Opt** | **31.66%** | **29.34%** |
| VND vs construction portfolio | 6.36% | 6.53% |
| VND + ILS vs VND | 0.64% | 0.54% |

- **Real-road example (Pune, 10 stops, 2 drivers):** 21.97 km with Hybrid VND vs 29.69 km with Nearest Neighbor, about **26% shorter**.
- **AI strategy selection:** on a small 2-case development panel, one LLM-proposed strategy was about **4.2% shorter** than the best trusted seed. This does **not** establish AI superiority, and the app says so.

> Numbers come from the project's own benchmarks. Re-run them with the scripts in `scripts/`.

## ⚡ Quick start

### 1. Backend

Python 3.12 (64-bit) is recommended.

```bash
python -m venv venv
# Windows (PowerShell):  .\venv\Scripts\Activate.ps1
# macOS / Linux:         source venv/bin/activate

python -m pip install -r requirements.txt
python -B -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

### 2. Frontend (new terminal)

```bash
cd web
npm ci
npm run dev
```

Open **http://localhost:5173**. API docs are at **http://127.0.0.1:8000/docs**.

No API keys or `.env` file are needed for normal routing.

### 3. Optional: local AI (Evolution Lab)

```bash
ollama pull qwen3:1.7b
ollama serve
```

On a CPU-only laptop, the first model load can take a couple of minutes, so keep the model warm (`ollama run qwen3:1.7b --keepalive 30m "ok"`) before running Evolution.

## 🧭 How to use it

1. **Home → Set up your first plan.**
2. **Route Plan:** choose *Synthetic Demo* (offline) or *Real Road Routing*, set drivers and stops, then **Generate Plan**.
3. **Optimize Routes** and inspect each driver's stops and distance.
4. **Compare:** run the route comparison to see validated results against the Nearest Neighbor baseline.
5. **Evolution (optional):** let a local LLM propose a strategy, then apply it to your plan.

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["React + TypeScript<br/>map dashboard"] -->|/api| API["FastAPI<br/>routers"]
    API --> ENG["Routing engine<br/>constructors · VND · ILS"]
    ENG --> VAL["Independent validator"]
    API --> OSRM[("OSRM<br/>road distances")]
    API -.optional.-> OLL[("Ollama<br/>local LLM")]
    ENG --> FP["FleetProblem<br/>immutable matrix + fingerprint"]
```

```
api/        FastAPI routers (instances, routing, optimization, strategies, results)
engine/     Algorithms: baselines, routing, road (OSRM), strategies, evaluation
web/        React + TypeScript + Vite frontend
tests/      Unit and integration tests
scripts/    Benchmarks, audits and smoke tests
docs/       Methodology, workflow and quality reports
```

### Design principles

- **Immutable problem, fair comparison.** All algorithms read the same frozen distance matrix.
- **Never trust the solver.** A separate validator recomputes cost and checks feasibility.
- **Strictly improving moves.** A local-search move is accepted only if total distance really drops.
- **Fail closed.** If the LLM times out or returns an invalid answer, nothing is applied and your current routes stay unchanged.
- **Declarative AI.** The model chooses from supported configurations. It never executes code.

## 🧪 Testing

```bash
python -B -m pytest -o addopts= -p no:cacheprovider -p tests.offline_guard tests/unit tests/integration/test_api.py tests/test_foundation.py --deselect=tests/test_foundation.py::test_env_example_exists
npm --prefix web test
python -B scripts/smoke_completed_workflow.py
```

## ⚠️ Scope and limitations

RouteIQ minimizes **total fleet distance with balanced stop counts**. It does **not** model vehicle capacity, time windows, service times, live traffic or fleet finish time. Heuristics give good solutions, not guaranteed optimal ones.

<details>
<summary><b>Operational notes (click to expand)</b></summary>

- This is a local capstone service. **Do not expose it publicly.** Plans, results and jobs live in memory and are lost on restart. Run a single backend process.
- Real-road mode needs internet access (OSRM for distances, OpenStreetMap for tiles). If geometry fails, roads are shown as missing, and straight lines are never substituted.
- Address lookup is not configured. Use the map or enter coordinates.
- `engine/evolution`, `engine/heuristics`, `engine/llm` and `engine/sandbox` hold an older executable-code workflow kept as a **legacy research feature**. Restricted builtins are not a secure sandbox, so do not expose it to untrusted code.
- A historical four-arm study did **not** establish an LLM advantage. See `docs/controller-value-evaluation.md`.

</details>

## 📚 Documentation

- [Completed product workflow](docs/completed-product-workflow.md)
- [Product quality pass](docs/product-quality-pass.md)
- [Controller value evaluation](docs/controller-value-evaluation.md)
- [Archived previous README](docs/archive/readme-before-quality-20261126.md)

## 👥 Team

B.Tech CSE capstone project, Group P34.

| Name | Role |
|---|---|
| _Your name_ | Backend, OSRM integration and testing |
| _Teammate name_ | _Role_ |
| _Teammate name_ | _Role_ |

_Replace the placeholders with real names and roles._

## 🙏 Acknowledgements

[OSRM](https://project-osrm.org/) · [OpenStreetMap](https://www.openstreetmap.org/) · [Ollama](https://ollama.com/) · [FastAPI](https://fastapi.tiangolo.com/) · [React](https://react.dev/) · [Leaflet](https://leafletjs.com/)
