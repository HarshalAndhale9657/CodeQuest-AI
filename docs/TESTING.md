# Testing

## Backend

```bash
cd backend
python -m pip install -e ".[dev]"
python -m pytest                       # uses Docker if the judge image exists, else the local runner
CQ_RUNNER=docker python -m pytest      # force the container sandbox
```

`tests/conftest.py` blanks `OPENAI_API_KEY` and `GEMINI_API_KEY`, so the suite never calls a model or spends credit.

Last recorded run: **316 passed in 172.84 s** on 3 Dec 2026 (Windows 11, Python 3.12.0, `CQ_RUNNER=local`). No CI workflow runs these tests yet.

| File | Tests | Covers |
|---|---:|---|
| `test_content.py` | 63 | Every mission validates; references pass all tests; starters fail; counterexamples never flag a reference and always expose debug starters; public view has no secrets |
| `test_predict.py` | 39 | Answer parsing (Python and JSON literals); every cell of the predict matrix; prompts never reuse a test input and probe the mission's trap; a misconception never reveals the answer |
| `test_mentor.py` | 25 | Counterexamples (minimal, exclude every test input, survive infinite loops); ladder monotonicity; hint 4 blanks the learner's own line; unlock gate; leak guard including Unicode tricks; Mistake Memory recurring/beaten; Elo; adaptive next-up |
| `test_companion_chat.py` | 22 | Answer-seeking refused without a model call; deterministic modes; grounding; one strict retry on code; rules fallback on failure or quota; budget and preference gating; endpoint auth and rate limit |
| `test_roadmap.py` | 21 | Catalogue covers every topic; prerequisite order; deterministic plans that fit the week; deadlines compress then trim; recurring mistakes first; coach notes rejected for code, links or invented numbers; export and delete account |
| `test_sandbox.py` | 19 | 16 parametrised attacks (files, network, processes, memory, loops, output) contained; verdict forgery and fake result markers rejected; hard exits |
| `test_signals_api.py` | 18 | One prediction per attempt; fragile passes reported after the verdict and holding back credit; mission rules; journey privacy; portfolio growth; the Priya seed tells one story everywhere |
| `test_ai.py` | 17 | Off without providers; caching; model sees only the note; shape, inline-code and fact checks; leak guard end to end; provider fall-through; circuit breaker; budget cap, reservation and persistence |
| `test_journey.py` | 14 | Steps classified by outcome and AST identity; diffs; debugging styles; Error Quotient as in Jadud; self-report agreement |
| `test_portfolio.py` | 14 | Public portfolio; Codeforces import and cache; failures recorded, last good snapshot kept; handle validation; typing results; mistakes timeline |
| `test_extension.py` | 13 | Detectors inside class methods; pairwise loops not flagged; approach check; progressive concept hints; pairing and extension endpoints; sync feeds Mistake Memory |
| `test_insights.py` | 11 | Hint-free and first-try trends; struggle map; mistake lanes; robustness counts; old saved states still load |
| `test_typing.py` | 10 | Corpus is typeable Python; speed computed on the server, impossible runs rejected; own code becomes a drill after a solve |
| `test_judge.py` | 9 | All four verdicts from one submission; mistake fusion; hidden tests never leak; syntax errors; print vs return; base case; missing function |
| `test_pass_review.py` | 9 | Fragile passes fail the search; correct solutions survive it; hangs count as counterexamples; forbidden calls reported with their line |
| `test_api.py` | 7 | Auth required; challenge view hides secrets; the full Priya demo flow over HTTP; rate limit; Arena accepts an index only; judge retry after a sandbox blip |
| `test_demo_seed.py` | 5 | Priya's fixture matches a fresh judge run, so the demo cannot drift from what the judge really does |

On Windows the local runner cannot use POSIX resource limits, and `os.fork`, `os.killpg` and `ctypes.CDLL(None)` fail with `AttributeError` before the tripwire; `test_sandbox.py` accepts that as contained on Windows only.

## Web app

```bash
cd frontend
npm install
npm run typecheck      # tsc --noEmit
npm run lint           # design-token check + ESLint
npm run build
```

There are no automated UI tests.

## Extension

`extension-tests/` holds two browser harnesses that run the real side panel against a fake LeetCode judge server: a side-panel suite (pairing, hints, approach routing, code review, jailbreak refusal, HTML injection, submission cards, network failure and retry) and a submission-pipeline suite (page hook → validator → service worker → API). They need a local API and a browser; see [EXTENSION.md §12](EXTENSION.md#12-testing-the-extension).
