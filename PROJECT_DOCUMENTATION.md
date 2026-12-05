# RouteIQ: Complete Project Documentation

**Version:** 1.0.0  
**Document scope:** Current repository implementation and verified active workflow  
**Primary audience:** Developers, evaluators, project reviewers, and maintainers

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Current Product Scope](#3-current-product-scope)
4. [Technology Stack](#4-technology-stack)
5. [System Architecture](#5-system-architecture)
6. [Repository Structure](#6-repository-structure)
7. [Backend Architecture](#7-backend-architecture)
8. [Canonical Fleet Problem](#8-canonical-fleet-problem)
9. [Optimization Algorithms](#9-optimization-algorithms)
10. [Independent Validation](#10-independent-validation)
11. [Synthetic and Road Modes](#11-synthetic-and-road-modes)
12. [Strategy Evolution](#12-strategy-evolution)
13. [Adaptive Search](#13-adaptive-search)
14. [REST API](#14-rest-api)
15. [Frontend Architecture](#15-frontend-architecture)
16. [Frontend Workflow](#16-frontend-workflow)
17. [State and Persistence](#17-state-and-persistence)
18. [Testing Strategy](#18-testing-strategy)
19. [Local Installation and Setup](#19-local-installation-and-setup)
20. [Running the Application](#20-running-the-application)
21. [Ollama and AI Setup](#21-ollama-and-ai-setup)
22. [Benchmarking and Research Scripts](#22-benchmarking-and-research-scripts)
23. [Security and Safety](#23-security-and-safety)
24. [Current Limitations](#24-current-limitations)
25. [Known Legacy Areas](#25-known-legacy-areas)
26. [Troubleshooting](#26-troubleshooting)
27. [Maintenance Guide](#27-maintenance-guide)
28. [Future Work](#28-future-work)

---

## 1. Executive Summary

RouteIQ is a fleet route-planning and optimization research application. It allows a user to create a delivery plan containing a depot, delivery stops, and multiple drivers, then compare and optimize routes on the same validated distance matrix.

The application has two main components:

- A React + TypeScript frontend for plan creation, map visualization, route comparison, optimization, and strategy evolution.
- A FastAPI + Python backend containing instance generation, distance matrices, routing algorithms, independent solution validation, optimization jobs, and optional local Ollama integration.

The central objective is to minimize the sum of all driver route distances. Total distance is the primary objective. The longest individual route is reported as a secondary diagnostic and is not silently added to the objective as a weighted cost.

The active optimization implementation is a trusted hybrid system built around immutable `FleetProblem` objects. It includes:

- Historical nearest-neighbor and 2-opt baselines.
- A constructor portfolio.
- Variable Neighborhood Descent (VND).
- Iterated Local Search (ILS).
- A bounded declarative strategy workflow.
- Optional adaptive selection using a local Ollama model.
- Independent route and matrix validation.

RouteIQ is designed as a local or internal capstone application. It does not implement durable database storage or account/authentication systems.

---

## 2. Problem Statement

A fleet-routing problem begins with:

- One depot.
- `N` delivery stops.
- `K` drivers.
- A distance or travel-cost matrix between all locations.
- Optional balanced stop-count bounds.

The solver must produce exactly one route per driver. Each route starts and ends at the depot and contains no interior depot visit. Every stop must be assigned to exactly one route. The combined fleet objective is:

```text
total distance = sum(route distance for every driver)
```

For each driver, the route distance is the sum of matrix edge costs in route order. A road-mode route uses OSRM road distances in meters. A synthetic route uses Euclidean distance in abstract map units.

---

## 3. Current Product Scope

### Included

- Synthetic uniform or clustered stop generation.
- Real-road mode using geographic coordinates.
- 1–20 drivers.
- 5–200 stops in synthetic mode.
- 5–99 stops in road mode.
- Optional balanced or fixed stop-count workload constraints.
- Nearest Neighbor and 2-opt baseline results.
- Portfolio, VND, and VND + ILS optimization.
- Strategy development and application.
- Adaptive Ollama-assisted operator/configuration selection.
- Live route and optimization progress state.
- Interactive Leaflet/OpenStreetMap display.
- Independent solution feasibility and distance verification.
- Matrix and problem fingerprints for identity checks.
- In-memory optimization and strategy jobs.
- JSON/checkpoint evidence for strategy experiments.

### Not Included

- Vehicle capacity constraints.
- Pickup and delivery pairing.
- Time windows.
- Customer service times.
- Live traffic.
- Live GPS tracking.
- Driver schedules or shift completion times.
- Fuel or cost models.
- Driver capacity by weight or volume.
- Address geocoding.
- Authentication or user accounts.
- Mobile applications.
- Durable database-backed plans.
- Production isolation or public multi-tenant hosting.

An important distinction is that summed driving minutes are presented as driver effort, not as the fleet's concurrent finish time. A result containing three routes of 30, 40, and 50 minutes represents 120 total driver-minutes, not necessarily a fleet finish time of 50 minutes.

---

## 4. Technology Stack

### Backend

| Component | Technology |
|---|---|
| Language | Python 3.10+ |
| API | FastAPI |
| ASGI server | Uvicorn |
| Validation | Pydantic 2 |
| Numerical operations | NumPy |
| HTTP client | httpx |
| Test framework | pytest |
| Local AI | Ollama structured JSON |
| Road network | OSRM public or self-hosted endpoint |

### Frontend

| Component | Technology |
|---|---|
| UI library | React 18 |
| Language | TypeScript 5 |
| Build system | Vite 5 |
| Map | Leaflet and react-leaflet |
| Charts | Recharts |
| Styling | Custom CSS and Tailwind-related setup |
| Tests | Node test runner and browser workflow scripts |

### Supporting Tools

- Python virtual environment under `venv/`.
- JSON checkpoints under `runs/`.
- Environment template at `.env.example`.
- OpenStreetMap tiles for the interactive map.

---

## 5. System Architecture

```text
+-------------------------+
| React/TypeScript UI     |
| Planning, Compare, Lab  |
+-----------+-------------+
            |
            | HTTP / JSON
            v
+-------------------------+
| FastAPI Routers         |
| instances, routing,     |
| optimization, strategy  |
+-----------+-------------+
            |
            v
+-------------------------+
| Engine                 |
| routing, road, strategy|
| evaluation, validation |
+-------------------------+
            |
            v
+-------------------------+
| In-Memory Stores       |
| instances, jobs, routes|
+-------------------------+
            |
            v
+-------------------------+
| External Services      |
| OSRM, Ollama           |
+-------------------------+
```

### Request flow

1. The frontend creates a plan with `/api/instances`.
2. The backend creates a `FleetProblem` and immutable distance matrix.
3. Historical baseline routes are requested through `/api/routing/solve`.
4. Optimization work can be submitted through `/api/optimization/jobs`.
5. FastAPI runs the optimizer in a background task.
6. The frontend polls the optimization job.
7. The backend independently validates the resulting routes.
8. A valid completed result is stored in memory and shown in the UI.

Draft state and optimization state are also synchronized in the browser. The browser must not treat old routes as belonging to an edited draft.

---

## 6. Repository Structure

```text
routeIQ-master/
├── api/
│   ├── main.py
│   ├── models.py
│   ├── storage.py
│   └── routers/
├── engine/
│   ├── baselines/
│   ├── evaluation/
│   ├── evolution/
│   ├── heuristics/
│   ├── instances/
│   ├── llm/
│   ├── road/
│   ├── routing/
│   ├── sandbox/
│   └── strategies/
├── web/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── types/
│   ├── tests/
│   ├── public/
│   └── package.json
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── manual/
│   ├── fixtures/
│   └── data/
├── scripts/
├── examples/
├── runs/
├── .kiro/steering/
├── requirements.txt
├── pytest.ini
├── .env.example
└── README.md
```

### Major areas

- `api/`: HTTP models, application setup, in-memory state, and endpoints.
- `engine/routing/`: canonical routing problem, trusted plans, search algorithms, operators, and validation.
- `engine/road/`: OSRM client and road-mode models.
- `engine/strategies/`: declarative strategy evolution and adaptive controllers.
- `engine/evaluation/`: benchmark cases, fitness, reporting, feedback, and selection.
- `engine/evolution/`: legacy executable-code evolution loop.
- `engine/heuristics/`: legacy score-based heuristic implementation.
- `engine/sandbox/`: legacy heuristic code validation/execution components.
- `web/src/services/`: API communication and frontend workflow logic.
- `web/src/components/`: planning, map, comparison, and evolution UI.
- `scripts/`: benchmark, audit, smoke, and research entry points.

---

## 7. Backend Architecture

### FastAPI application

`api/main.py` creates the application, adds CORS middleware, redacts request-validation details, and includes the following routers:

- `/api/instances`
- `/api/routing`
- `/api/evolution`
- `/api/results`
- `/api/strategy-experiments`
- `/api/optimization`

It also exposes:

- `GET /api/health`
- `GET /api/system/status`
- `POST /api/system/test-llm`

Unexpected exceptions are logged with only an error type and returned as a generic internal-request-failure response. API keys and rejected request values are not returned.

### In-memory storage

`api/storage.py` stores:

- Instances.
- Evolution runs.
- Routing results.
- Optimization and strategy job state is kept in the corresponding routers.

Storage limits include:

- Maximum 100 instances.
- Maximum 100 evolution runs.
- Maximum 2 active evolution runs.
- Maximum 50 optimization jobs.
- Maximum 2 active optimization jobs.
- Maximum 20 strategy jobs.
- Maximum 2 active strategy experiments.

Expensive endpoint admission is controlled by a bounded 4-slot semaphore.

A server restart discards instances, routes, and jobs. A page reload can no longer restore a plan by backend identity unless the backend instance still exists.

---

## 8. Canonical Fleet Problem

The central data contract is `engine/routing/problem.py::FleetProblem`.

### Required fields

- Schema version.
- Depot ID.
- Ordered stop IDs.
- Complete immutable distance matrix.
- Distance units.
- Matrix directionality.
- Number of drivers.
- Optional workload constraints.
- Optional coordinates.
- Coordinate system.
- Matrix provenance.
- Objective.
- Instance/search seeds.

The matrix order is:

```text
[depot, stop 1, stop 2, ..., stop N]
```

It must have `(N + 1) × (N + 1)` elements.

### Immutability

`FleetProblem` is a frozen Pydantic model. It forbids extra fields and rejects NaN or infinite values. The matrix returned through `matrix_array()` is a read-only NumPy view.

### Fingerprints

Two fingerprints are used:

- `matrix_fingerprint`: hashes only the distance matrix.
- `fingerprint`: hashes the problem contract, excluding search seed.

These fingerprints prevent stale results from being presented for a modified or incompatible plan.

### Workload constraints

The default policy is `balanced_stop_count`. For `N` stops and `K` drivers:

```text
lower bound = floor(N / K)
upper bound = ceil(N / K)
```

The frontend supports:

- A balanced policy with per-driver bounds.
- A fixed policy assigning each driver a specific stop count.

The workload data is indexed by driver slot, not by a mutable driver name or ID.

---

## 9. Optimization Algorithms

### 9.1 Historical Nearest Neighbor

Nearest Neighbor starts from the depot and repeatedly visits the closest unvisited stop. In the current fleet implementation, assignment is separate from routing. Historical fleet routing uses the historical angular round-robin assignment.

### 9.2 Nearest Neighbor + 2-Opt

The historical 2-opt baseline applies NN construction and improves each driver's route by reversing route segments. It preserves the historical assignment definition.

### 9.3 Constructor Portfolio

The trusted portfolio evaluates multiple feasible constructions:

- Legacy NN.
- Legacy 2-opt.
- Multiple NN starts.
- Cheapest insertion.
- Contiguous sweep.
- An ordered feasible seed.

Each candidate is independently validated and measured against the exact canonical problem. The best valid candidate becomes the search starting solution.

### 9.4 Variable Neighborhood Descent

VND applies a sequence of trusted neighborhood operators:

- Relocate.
- Swap.
- 2-opt.
- 2-segment relocation.
- Cross-relocate.
- Cross-exchange.

After a strict improvement, VND restarts from the first configured operator. If an operator does not improve the current solution, the next neighborhood is tried.

### 9.5 Iterated Local Search

ILS can perturb the current incumbent and rerun local search. The implementation supports:

- Seeded perturbation moves.
- A bounded diversification count.
- A repeated local search cycle.
- Operation and time limits.

VND + ILS combines diversification with VND improvement.

### 9.6 Work budgets

Optimization is bounded by both:

- Operation count.
- Wall-clock seconds.

The backend also limits operator calls and moves per operator. The frontend allows up to:

- 500,000 operations.
- 30 seconds.
- Search seed 0–4294967295.

The UI and backend report actual work, operation limits, elapsed runtime, termination reasons, budget exhaustion, and truncated neighborhoods.

---

## 10. Independent Validation

Every route is checked independently through `engine/routing/validation.py`.

The validator requires:

- Exactly one route per driver slot.
- Every route starts at the depot.
- Every route ends at the depot.
- No interior depot visits.
- Every stop ID is known.
- Every stop appears exactly once.
- Driver stop counts satisfy workload bounds.
- Route distance is finite and nonnegative.
- Fleet total distance is finite.

The idle convention is `[depot, depot]`, with distance 0.

The application never trusts solver-supplied route cost. The validator recomputes route costs from the matrix.

An optimization result is published only if:

- The result fingerprint matches the plan.
- Matrix storage matches the canonical matrix.
- Route distances match independently recomputed distances.
- The solution is feasible.
- The search completed according to its execution contract.

Incomplete strategy attempts do not replace a previous completed route.

---

## 11. Synthetic and Road Modes

### Synthetic mode

Synthetic coordinates are represented in Cartesian 2D space. The default display range is 0–100.

Supported layouts:

- `uniform`: randomly distributed stops.
- `clustered`: clustered stop distribution.

Distance is calculated using Euclidean distance. The returned unit is `map_units`.

### Road mode

Road mode accepts `[longitude, latitude]` coordinate pairs.

The backend uses OSRM:

1. `/table/v1/driving/...` obtains a road distance/duration matrix.
2. Distances are used as the canonical optimization matrix.
3. `/route/v1/driving/...` obtains route geometry and duration for display.

The matrix unit is meters.

Failed road geometry does not invent straight-line segments. The route remains missing geometry and is marked with a geometry error. Matrix failure is a server-level 503 because optimization cannot proceed without a valid road matrix.

OSRM responses are cached in `runs/.road_cache/` when cache is enabled.

### Map display

The frontend uses Leaflet and OpenStreetMap tiles. Map components render depot and stop markers and display road geometry when available.

RouteIQ does not provide address lookup or geocoding.

---

## 12. Strategy Evolution

The active strategy system is located in `engine/strategies/`. It uses declarative Pydantic configurations rather than generating and executing Python code.

### Strategy configuration

Each strategy contains:

- Construction policy.
- Ordered operator list.
- Scheduling policy.
- Strict improvement policy.
- Perturbation policy.
- Acceptance policy.
- NN attempts.
- Maximum operator calls.
- Maximum moves per operator.
- 2-opt iterations.
- ILS iterations.
- Perturbation moves.
- Maximum diversifications.

The model proposes supported configuration values. The host validates every proposal before it reaches a solver.

### Product evolution workflow

The product lab uses two trusted seeds:

1. Legacy 2-opt.
2. Nearest-neighbor starts followed by 2-opt.

It can run:

- Offline candidate/host evaluation.
- Local Ollama proposals.

An Ollama proposal is only applicable after an independently completed development panel. Development mean distance is never interpreted as the distance of the currently selected road or synthetic plan.

Applying a strategy recomputes routes on the current plan.

### Verification rules

Before a strategy is applicable, verification checks:

- Full completed development panel.
- Correct experiment configuration.
- Strategy creation/source record.
- Strategy configuration fingerprint.
- Search scope.
- Bounded evaluation budgets.
- Provider mode for Ollama strategies.
- Independent panel completion.

Incomplete or failed attempts retain the previous completed route.

---

## 13. Adaptive Search

Adaptive search is a bounded feedback workflow. It does not train or fine-tune a model.

The host sends:

- Aggregate FleetProblem features.
- Aggregate work and distance feedback.
- Operator statistics.
- Remaining operation/time allowance.
- Stagnation and checkpoint information.

The LLM can propose:

- Continue.
- Reorder trusted operators.
- Diversify.
- Stop.
- A bounded operation slice.

The LLM cannot provide executable code or select arbitrary host operations outside the strict provider schema.

### Required fallback behavior

- Invalid provider response: fail closed.
- Invalid initial selection: retain the deterministic schedule.
- Ollama unavailable: use explicit deterministic fallback.
- Feedback failure: retain the trusted schedule.
- Inference timeout or budget failure: no random search is substituted.

Fallback attribution is recorded in the evidence payload.

---

## 14. REST API

### Health and system

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | API health |
| GET | `/api/system/status` | Capability status without secrets |
| POST | `/api/system/test-llm` | Legacy live LLM connectivity test |

### Instances

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/instances` | Create synthetic or road instance |
| GET | `/api/instances/{instance_id}` | Retrieve retained instance |

Example synthetic request:

```json
{
  "num_stops": 20,
  "num_drivers": 3,
  "seed": 42,
  "layout": "uniform",
  "mode": "synthetic"
}
```

Example road request:

```json
{
  "num_stops": 5,
  "num_drivers": 2,
  "mode": "road",
  "depot_coords": [77.2090, 28.6139],
  "stop_coords": [
    [77.2100, 28.6200],
    [77.2200, 28.6150],
    [77.2300, 28.6100],
    [77.2000, 28.6050],
    [77.2150, 28.6250]
  ]
}
```

### Routing

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/routing/solve` | Run nearest neighbor, 2-opt, or legacy evolved route |

### Optimization jobs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/optimization/jobs` | Start portfolio/VND/ILS/strategy/adaptive optimization |
| GET | `/api/optimization/jobs/{job_id}` | Poll status |
| POST | `/api/optimization/jobs/{job_id}/cancel` | Request cancellation |

Example:

```json
{
  "instance_id": "inst_example",
  "method": "vnd",
  "operations": 100000,
  "seconds": 10,
  "search_seed": 42
}
```

### Comparison

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/results/{instance_id}/comparison` | Get server-verified available method results |

### Strategy experiments

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/strategy-experiments` | Start strategy experiment |
| POST | `/api/strategy-experiments/provider/check` | Check local Ollama inventory |
| GET | `/api/strategy-experiments/{job_id}` | Poll experiment status |
| GET | `/api/strategy-experiments/{job_id}/history` | Read generation history |
| GET | `/api/strategy-experiments/{job_id}/strategies/{strategy_id}` | Read strategy record |
| GET | `/api/strategy-experiments/{job_id}/export` | Export evidence |
| POST | `/api/strategy-experiments/{job_id}/cancel` | Cancel |
| POST | `/api/strategy-experiments/{job_id}/resume` | Resume interrupted experiment |

### Legacy evolution

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/evolution/runs` | Start legacy executable heuristic evolution |
| GET | `/api/evolution/runs/{run_id}` | Poll |
| GET | `/api/evolution/runs/{run_id}/best` | Get winner |
| POST | `/api/evolution/runs/{run_id}/cancel` | Cancel |

The legacy evolution area is not the active declarative UI and must not be interpreted as a production sandbox.

---

## 15. Frontend Architecture

### Entry point

`web/src/main.tsx` mounts `<App />` into the `root` element.

### Root state

`web/src/App.tsx` owns:

- View hash navigation.
- Current draft.
- Saved instance.
- Route result map.
- Selected method and driver.
- Optimization job identity.
- Comparison progress.
- Busy/error state.
- Restore state.
- Strategy lab visited state.

### Main components

| Component | Responsibility |
|---|---|
| `Home` | Entry/navigation screen |
| `SetupWizard` | Guided plan creation |
| `PlanningWorkspace` | Persistent setup/results workspace |
| `InteractiveMap` | Leaflet map and route markers |
| `RouteVisualization` | Route path and stop display |
| `OptimizationControls` | Operation/time/search seed controls |
| `OptimizationDetails` | Search evidence and telemetry |
| `CompareScreen` | Independent route comparison |
| `StrategyLab` | AI strategy experiments |
| `AdaptiveActivity` | Adaptive checkpoint activity |
| `EvaluationSummary` | Development/evaluation evidence |

### Frontend services

| Service | Responsibility |
|---|---|
| `api.ts` | HTTP and polling |
| `workflow.ts` | Plan validation and plan creation |
| `planning.ts` | Draft identity |
| `product.ts` | Route verification and job status |
| `comparison.ts` | Comparison job orchestration |
| `optimizationAttempts.ts` | Browser attempt history |
| `routeEvidence.ts` | Completed route evidence |
| `experiments.ts` | Strategy experiment presentation |

---

## 16. Frontend Workflow

### Home

The Home view lets a user create or return to a route plan.

### Route Plan

The Route Plan view contains setup controls and a live map. The user can:

- Switch synthetic/road mode.
- Set stops and drivers.
- Set workload behavior.
- Generate a plan.
- Run nearest neighbor or 2-opt.
- Start portfolio/VND/ILS/strategy/adaptive optimization.
- Cancel an active optimization.
- Inspect route details and driver metrics.

Edits to the draft hide stale routes. A route remains tied to the saved plan fingerprint until the user generates a new plan.

### Compare

The Compare view displays available and server-verified results.

It distinguishes:

- Completed verified routes.
- Shorter incomplete incumbents.
- Failed or unverified measurements.
- Historical NN baseline savings.

A completed route is the dependable recommendation.

### Evolution

The Evolution or Strategy Lab view starts and monitors strategy experiments.

The UI requires Ollama for the product AI workflow and only permits applying a fully completed, independently verified strategy.

---

## 17. State and Persistence

### Backend persistence

The backend primarily uses in-memory dictionaries.

- `runs/strategy-api/{job_id}/checkpoint.json` stores strategy experiment state.
- Road cache uses `runs/.road_cache/`.
- Research scripts may write benchmark JSON in `runs/`.

Application plan instances and optimization jobs are not durable.

### Frontend persistence

The browser stores the selected plan and optimization attempt metadata through local storage. The backend remains the authority for route validity.

At startup, the frontend attempts to reattach to the saved plan. If the backend no longer has the plan or identity differs, it reports a restoration failure and asks the user to create a new plan.

SPA hash navigation preserves the current draft. A full reload does not provide a durable draft in the absence of backend retention.

---

## 18. Testing Strategy

### Python tests

Test categories include:

- Baseline routing.
- Fleet problem validation.
- Trusted routing.
- Hybrid search.
- Incumbent selection.
- OSRM and road errors.
- API integration.
- Strategy evolution.
- Adaptive controllers.
- Benchmarks and audit behavior.
- LLM and parser behavior.
- Legacy executor timeouts.
- Quality contracts.

The pytest configuration enables coverage for `engine/`.

The offline test guard prevents accidental external network access.

### Frontend tests

The frontend package contains Node workflow tests and browser smoke tests. Browser smoke tests use local solver results and labeled fixtures and block external browser requests.

### Test commands

Backend test suite:

```powershell
python -B -m pytest -o addopts= -p no:cacheprovider -p tests.offline_guard tests/unit tests/integration/test_api.py tests/test_foundation.py --deselect=tests/test_foundation.py::test_env_example_exists
```

Frontend unit tests:

```powershell
npm --prefix web test
```

Browser workflow smoke tests:

```powershell
npm --prefix web run test:browser
```

Build:

```powershell
npm --prefix web run build
```

Completed workflow smoke:

```powershell
python -B scripts/smoke_completed_workflow.py
```

---

## 19. Local Installation and Setup

### Prerequisites

- Windows PowerShell.
- Python 3.10 or newer.
- Node.js and npm.
- Optional Ollama installation for AI features.
- Network access for real OSRM road mode.

### Clone/open project

Open a terminal in the repository root:

```powershell
cd C:\path\to\routeIQ-master
```

### Python setup

Create a virtual environment:

```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

The repository already contains a Windows virtual environment in some working copies, but a clean setup should recreate it.

### Frontend setup

```powershell
cd web
npm ci
cd ..
```

`npm ci` is preferable for a clean reproducible install.

### Environment

Copy the template only if using the legacy live-LLM or provider integrations:

```powershell
Copy-Item .env.example .env
```

Do not commit `.env`. Conventional synthetic routing and optimization do not require API credentials.

---

## 20. Running the Application

### Start the backend

From the repository root:

```powershell
.\venv\Scripts\Activate.ps1
python -B -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

Verify:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/health
```

API documentation is normally available at:

- `http://127.0.0.1:8000/docs`
- `http://127.0.0.1:8000/redoc`

### Start the frontend

In another terminal:

```powershell
cd web
npm run dev
```

Open the Vite URL, normally:

```text
http://localhost:5173
```

Vite proxies `/api` requests to `http://127.0.0.1:8000`.

### Development notes

- Use one backend worker/process.
- Do not expose the service publicly.
- Restarting the backend discards plans and jobs.
- Avoid concurrent benchmark workloads during test/runtime measurements.

---

## 21. Ollama and AI Setup

The active product strategy workflow is designed for local Ollama.

Install Ollama separately and pull the default model:

```powershell
ollama pull qwen3:1.7b
ollama list
ollama serve
```

If Ollama is already running, do not start a second server.

The provider uses Ollama's native structured JSON capabilities. A configured provider:

- Must be loopback-only.
- Must match the exact requested model name.
- Must pass an inventory/model check.
- Cannot silently substitute a different model.

Inference remains local but hardware and latency vary.

The model:

- Does not receive executable-code authority.
- Does not receive arbitrary route mutation authority.
- Proposes strict strategy configuration or adaptive action data.
- Is subject to host validation and bounded budgets.

---

## 22. Benchmarking and Research Scripts

The repository includes scripts for reproducible research and evidence:

| Script | Purpose |
|---|---|
| `scripts/run_controller_benchmark.py` | Run/reconstruct controller benchmark |
| `scripts/run_paired_strategy_study.py` | Paired strategy study |
| `scripts/run_strategy_evolution.py` | Strategy evolution |
| `scripts/run_fleet_benchmark.py` | Fleet benchmark |
| `scripts/run_fleet_campaign.py` | Fleet benchmark campaign |
| `scripts/report_strategy_study.py` | Strategy study report |
| `scripts/audit_strategy_evidence.py` | Audit strategy evidence |
| `scripts/audit_fleet_benchmark.py` | Audit fleet benchmark |
| `scripts/smoke_completed_workflow.py` | Completed product workflow smoke |

### Benchmark findings policy

RouteIQ documentation distinguishes:

- Historical source-frozen experiments.
- Reproducible audit results.
- Newly frozen controller-v2 experiments.
- Missing measurements.

Old source-frozen experiments must not be resumed after code changes. A changed codebase requires a newly frozen protocol.

Reports should retain:

- Completed-only measurements.
- Bounded-incumbent comparisons.
- Actual work and runtime.
- Missing/failure counts.
- Case-level uncertainty.
- Paired arm identity.

---

## 23. Security and Safety

### API security

- Generic error responses.
- No secret values in status responses.
- CORS limited to local frontend origins.
- Input length and numeric range validation.
- Expensive-operation admission limits.
- Loopback restrictions for Ollama checks.

### Legacy code safety

The repository contains an older executable-code heuristic feature. The legacy `engine/sandbox/` package is not a secure production isolation boundary.

Do not:

- Expose legacy evolution to arbitrary public code.
- Claim production-grade sandbox isolation.
- Rely on Python restricted builtins as a security boundary.
- Run untrusted code without process/resource controls.

The active declarative strategy workflow is safer because it only accepts structured Pydantic configuration.

### Secrets

Never commit:

- `.env`.
- API keys.
- Access tokens.
- Personal credentials.
- Provider logs containing secrets.

---

## 24. Current Limitations

1. State is in memory and is lost on restart.
2. There is no database or durable draft storage.
3. No authentication or multi-user isolation exists.
4. Synthetic road coordinates are user supplied.
5. Address lookup/geocoding is not implemented.
6. OSRM availability and network access determine real-road success.
7. Map geometry can fail independently of the distance matrix.
8. The public OSRM demo server is suitable for development, not guaranteed production use.
9. Adaptive and Ollama features require local hardware and setup.
10. Summed route minutes are not concurrent fleet finish time.
11. The code has no live traffic or GPS tracking.
12. Stops have no time windows or service durations.
13. Vehicles have no capacity constraints.
14. Fleet routing is not a public production service.

---

## 25. Known Legacy Areas

The repository intentionally retains older research functionality:

- `/api/evolution/runs`.
- `engine/evolution/`.
- `engine/heuristics/`.
- `engine/llm/`.
- `engine/sandbox/`.
- Legacy `.env` LLM integration.
- Executable heuristic generation.

These components preserve historical research compatibility. They are not the active UI workflow.

The README and steering files explicitly distinguish current code from legacy APIs. Documentation and changes should preserve historical implementations and research records rather than rewriting or backfilling results.

---

## 26. Troubleshooting

### Backend will not start

Check:

```powershell
python --version
python -m pip install -r requirements.txt
```

Make sure port 8000 is not in use.

### Frontend cannot reach API

Confirm:

- Backend is running on `127.0.0.1:8000`.
- Vite is running on port 5173.
- `/api` proxy configuration is intact.

### Plan is lost after refresh

The backend is expected to lose state after restart. Create the plan again.

### Road routing fails

Check:

- Internet/network access.
- OSRM endpoint availability.
- Coordinate count and validity.
- Coordinate order: `[longitude, latitude]`.

### Ollama is unavailable

Run:

```powershell
ollama list
ollama serve
```

Confirm `qwen3:1.7b` is installed:

```powershell
ollama pull qwen3:1.7b
```

Ollama is only needed for AI strategy features, not conventional routing.

### Optimization shows incomplete or failed

Review the `execution` evidence for:

- Termination reason.
- Operation/time limits.
- Budget exhaustion.
- Neighborhood truncation.
- Independent validation status.
- Errors.

Incomplete strategy attempts should retain the last completed route.

### External browser requests blocked

This is intentional in browser smoke tests. Browser evidence does not test live OSRM availability.

---

## 27. Maintenance Guide

### Adding a routing operator

1. Implement the operator in `engine/routing/operators/`.
2. Add it to `OPERATORS`.
3. Add it to `StrategyConfig` and product schema choices if it should be available to strategies.
4. Add strict unit tests.
5. Add independent validation tests.
6. Add benchmark/evaluation coverage if needed.

### Adding an API endpoint

1. Add Pydantic request/response models.
2. Add or update a router.
3. Enforce fingerprint/identity checks.
4. Add integration tests.
5. Update frontend API types and service methods.
6. Update this document.

### Changing FleetProblem

Treat it as a schema change.

- Increment or preserve the schema version contract deliberately.
- Update matrix/fingerprint behavior.
- Update adapters.
- Update frontend types.
- Run routing, road, benchmark, and integration tests.
- Do not silently change historical result semantics.

### Changing product strategy behavior

Update:

- Strategy schemas.
- Provider schema.
- Verification logic.
- Application budget logic.
- Frontend controls.
- Unit/integration tests.
- Research protocol documentation.

---

## 28. Future Work

Reasonable future extensions include:

- PostgreSQL or SQLite plan persistence.
- Redis or database-backed job queues.
- User authentication and project isolation.
- Address geocoding.
- Vehicle capacity constraints.
- Time windows.
- Service times.
- Shift and fleet completion metrics.
- Live traffic providers.
- Mobile-responsive enhancements.
- Docker Compose deployment.
- CI/CD workflows.
- OpenTelemetry/structured operational monitoring.
- Strategy result archival and comparison.
- Secure external model providers.
- Production-grade legacy code isolation.
- Multi-process optimization workers.

Future changes should preserve independent validation and never present development distances as current-plan distances.

---

## Quick Reference

### Start

```powershell
python -B -m uvicorn api.main:app --host 127.0.0.1 --port 8000
cd web
npm run dev
```

### Backend health

```text
GET http://127.0.0.1:8000/api/health
```

### Frontend

```text
http://localhost:5173
```

### Core objective

```text
Minimize sum of all validated driver route distances.
```

### Core invariant

```text
Every stop exactly once. Every route starts and ends at the depot.
```
