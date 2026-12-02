<h1 align="center">CodeQuest AI</h1>

<p align="center"><b>A Python practice platform that runs each test in isolation and explains every failure in plain language.</b><br>Hints get more specific but are checked so they never reveal the solution, and mistakes you repeat shape your next missions.</p>

<p align="center"><a href="https://codequest-ai-blond.vercel.app">Live demo</a> · <a href="#how-it-works">How it works</a> · <a href="#quickstart">Quickstart</a></p>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a></p>

<p align="center"><img src="docs/images/workspace-failure.png" width="900" alt="CodeQuest mission workspace: a buggy class_average submission gets 1 of 10 tests passed, per-test verdicts, and a Mistake Memory card that assigns a debugging mission for a recurring off-by-one error"></p>

Built by a team of three at the Vortexa Hackathon 2026 for problem statement E-02, "AI Coding Mentor & Debugging Missions". The brief and how each requirement maps to code and tests are in [docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md). A [prototype walkthrough video](https://drive.google.com/file/d/1IhBJMC5TJi_JOxqmZQ6HigkL5Eg9dfe7/view?usp=sharing) is on Google Drive.

## What it does

- **20 Python missions** across 5 difficulty tiers: 15 "build" missions and 5 "debug" missions where you fix a broken program within a line budget. Each mission has visible and hidden tests (at least 3 and 4, checked when the content loads).
- **Per-test verdicts.** Every test runs in a fresh process (a locked-down Docker container when Docker is available) and gets one of four verdicts: passed, wrong output, runtime error or timeout. Hidden tests show only the verdict and a coarse category, never their inputs or outputs.
- **Plain-language explanations.** Template-based messages say what went wrong, on which line, and show your variables at the moment of a crash on a visible test (for example, `scores = []`, `count = 0` before a division by zero).
- **A hint ladder that does not give the answer.** Up to four hints, from "where to look" to "your own line with one blank". A leak guard checks all shown hints against the reference solutions, and the next hint unlocks only after you change your code or wait 45 seconds.
- **Mistake Memory.** Eight AST-based detectors (off-by-one, unhandled empty input, print instead of return and others) feed it, but a mistake is recorded only when failing tests confirm it. When a mistake recurs, CodeQuest assigns a matching debug mission and re-ranks your next missions. Skills are tracked per concept with an Elo-style rating.
- **LeetCode Companion.** A Chrome/Edge side panel that knows which LeetCode problem you are on. It gives concept hints, checks your approach and reviews your code with the same detectors. With Auto-log on, your LeetCode submissions go into the same Mistake Memory. Requests for the full answer are refused by rules before any model is called.

AI is optional. Everything above works with no API key. With a key, a model may reword hint 1 (behind the same leak guard), write the Companion's chat replies and add notes to the roadmap, each behind output checks. The full feature list, including Predict Before You Run, the Debug Journey, the roadmap, the typing trainer and the sandbox Arena, is in [docs/FEATURES.md](docs/FEATURES.md).

## Results and quality

| Check | Result | Source |
|---|---|---|
| Backend test suite | 316 tests in 17 files, all passing (`pytest`, local runner, Python 3.12, run on 3 Dec 2026, 173 s) | [`backend/tests/`](backend/tests/), [docs/TESTING.md](docs/TESTING.md) |
| Hostile code | 16 attack programs (file reads, network, subprocess, fork, memory bomb, infinite loop, output flood and more) all get a contained verdict | [`test_sandbox.py`](backend/tests/test_sandbox.py) |
| Mission content | For every mission, the reference solution passes every test and the starter code does not | [`test_content.py`](backend/tests/test_content.py) |
| Sandbox Arena with Docker | 8 of 8 fixed attacks contained, recorded on 11 Oct 2026 | [docs/SECURITY.md §3](docs/SECURITY.md#3-verified-the-sandbox-arena) |
| Frontend | Type check and lint scripts only; no automated UI tests | [`frontend/package.json`](frontend/package.json) |
| CI | No CI workflow is configured | |

## How it works

```mermaid
flowchart LR
    W["Web app<br/>Next.js + Monaco"] -->|"submit (202) / poll"| API["FastAPI service"]
    X["LeetCode Companion<br/>MV3 side panel"] -->|"chat / sync"| API
    API -->|"queue"| J["Judge<br/>parse + AST detectors"]
    J -->|"code + one test<br/>(4 in parallel)"| S["Sandbox<br/>Docker, or local fallback"]
    S -->|"typed JSON result"| J
    J -->|"verdicts, explanations,<br/>mistakes"| L[("Learner model<br/>SQLite")]
    API --> H["Hint ladder<br/>+ leak guard"]
    H -.->|"optional: reword hint 1"| AI["OpenAI / Gemini"]
    L -->|"recurring mistake"| API
```

1. The web app posts your code. The API checks the size (64 KiB max) and rate limit (6 submissions a minute), returns `202` and queues the job for a pool of two judge workers.
2. The judge parses the code on the host, so syntax errors never run, and runs the static detectors on the AST.
3. Each test runs in a fresh container (or a fresh local process without Docker), up to four at a time. The harness serialises your return value to typed JSON and the **host** compares it with the expected value, so a custom `__eq__` cannot fake a pass.
4. The judge maps each run to one of the four verdicts, writes the explanations and strips hidden-test data from the public result.
5. A mistake confirmed by the failing tests goes into Mistake Memory. If it becomes recurring (seen in 2 of your last 5 attempts), the response includes an adaptation: a debug mission, re-ranked next missions and a pre-flight check.
6. The web app polls `GET /api/submissions/{id}` and renders the per-test results. Hints are separate requests that go through the unlock gate and the leak guard.

**The sandbox.** With Docker, every test gets a new container: `--network none`, read-only root filesystem, non-root user, all capabilities dropped, 256 MB memory with no swap, 32 processes, 1 CPU and file-size limits ([`runner.py`](backend/codequest/sandbox/runner.py)). Without Docker, a local fallback runs a fresh `python -I -S` process with a deadline, output caps, a scrubbed environment and an audit-hook tripwire. The fallback is reported as `"sandboxed": false` on `/api/health` and is not a security boundary.

More detail: [architecture](docs/ARCHITECTURE.md) (three-level diagrams, life of a submission, data model), [mentor engine](docs/MENTOR_ENGINE.md), [security model](docs/SECURITY.md), [API reference](docs/API.md).

## Quickstart

**Prerequisites:** Python 3.12+, Node.js 20+, and Docker if you want the real sandbox (without it the API falls back to the local runner).

```bash
git clone https://github.com/HarshalAndhale9657/CodeQuest-AI.git
cd CodeQuest-AI
cp .env.example .env            # optional; every feature works without AI keys

# 1. Sandbox image (optional, recommended)
docker build -f runner/Dockerfile -t codequest-judge:latest .

# 2. API on http://localhost:8000 (OpenAPI docs at /docs)
cd backend
python -m pip install -e ".[dev]"
python -m uvicorn codequest.api:app --reload --port 8000

# 3. Web app on http://localhost:3000 (in a second terminal, from the repo root)
cd frontend
npm install                     # postinstall copies Monaco into public/monaco
npm run dev
```

Open http://localhost:3000 and click **Try the demo as Priya**. `curl http://localhost:8000/api/health` shows which runner is active.

| Variable | Default | Purpose |
|---|---|---|
| `CQ_RUNNER` | `auto` | `docker`, `local`, or `auto` (Docker if the judge image exists, otherwise local) |
| `CQ_DOCKER_IMAGE` | `codequest-judge:latest` | Sandbox image name |
| `CQ_DB_PATH` | `codequest.db` | SQLite file |
| `CQ_ALLOWED_ORIGINS` | `http://localhost:3000` | Comma-separated web origins allowed by CORS |
| `OPENAI_API_KEY` | empty | Optional. Enables hint-1 rewording and the Companion's model replies |
| `GEMINI_API_KEY` | empty | Optional. Second provider for hint rewording |
| `CQ_AI_BUDGET_USD` | `2.0` | Spend cap for all AI calls, persisted in the database |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | Web app only: where the API lives |

The full list and production notes are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

**Tests:** `cd backend && python -m pytest`. Set `CQ_RUNNER=docker` to run the suite inside the container sandbox.

**Companion:** download [`extension.zip`](extension.zip) (or use the `extension/` folder of your clone), load it unpacked at `chrome://extensions`, then pair it with a 6-character code from the web app's **Settings → LeetCode Companion**. Step-by-step guide: [docs/EXTENSION.md](docs/EXTENSION.md).

## Project structure

```
backend/
  codequest/         FastAPI app (33 routes): judge, sandbox, hints, learner model, Companion API
    sandbox/         harness.py runs inside the sandbox; runner.py starts Docker or the local fallback
    analysis/        AST detectors, wrong-answer shapes, explanations, counterexample search
  tests/             pytest suite
content/
  challenges/        20 missions as YAML (description, starter code, tests, reference solutions)
  roadmap/, typing/  LeetCode roadmap catalogue (184 problems), typing snippets (32)
frontend/            Next.js web app
extension/           LeetCode Companion (Manifest V3)
extension-tests/     Browser harnesses for the extension, with a fake LeetCode judge server
runner/Dockerfile    Sandbox image
render.yaml          Render blueprint for the hosted API
docs/                Architecture, mentor engine, security, API, extension, deployment, testing
```

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic v2, Uvicorn, SQLite (WAL) |
| Code analysis | Standard library only: `ast`, `tokenize`, audit hooks |
| Sandbox | Docker (`python:3.12-slim` image), optional gVisor runtime |
| Web | Next.js 16, React 19, TypeScript, Tailwind CSS 4, TanStack Query, Monaco Editor |
| Extension | Chrome Manifest V3: side panel, service worker, content scripts |
| AI (optional) | OpenAI `gpt-4.1-nano` and `gpt-4.1-mini`, Gemini `2.0-flash-lite`, called with `urllib` (no SDK) |
| Hosting | Web app on Vercel, API on Render's free tier |

## Limitations

- **The hosted demo is not OS-sandboxed.** Render's free tier cannot start Docker containers, so the live API uses the local fallback runner and `/api/health` reports `"sandboxed": false`. The "Sandboxed" label in the editor header is static and does not reflect this. Run the API on a Docker host for the real sandbox.
- **Cold starts.** The free Render instance sleeps when idle; the first request took 52 s when this README was written. Its SQLite data resets on every redeploy.
- **Demo-grade accounts.** Sessions are anonymous bearer tokens with no password and no expiry.
- **Single process.** Rate limits and the judge pool live in memory, so the API must run as one Uvicorn worker. SQLite limits it to one node.
- **The audit-hook tripwire is not a boundary.** It turns blocked calls into readable errors; only the Docker runner isolates code.
- **Python only**, with 20 hand-written missions.
- **AI privacy.** With AI on, the Companion sends the problem text, your code and your messages to the model provider. Each learner can switch AI off.
- **Companion distribution.** It is not on the Chrome Web Store, and it depends on LeetCode's current page and network structure.

## Team

| Member | Commits | Contributions, from the git history |
|---|---:|---|
| [Harshal Andhale](https://github.com/HarshalAndhale9657) | 37 | Sandbox harness and runners, judge, hint ladder and leak guard, learner model, FastAPI service, Next.js web app, LeetCode Companion and its API, learning signals, roadmap, typing trainer, deployment and docs |
| [Mohit Mulik](https://github.com/MohitMulik) | 6 | 9 build missions and 4 debug missions, the typing-snippet corpus, pitch deck outline and demo script |
| [ThatAnacondaGuy](https://github.com/ThatAnacondaGuy) | 5 | Docker-by-default runner with automatic local fallback, macOS fixes for the local runner, portfolio with Codeforces and LeetCode import, first version of the AI wording layer |

## License

[MIT](LICENSE)
