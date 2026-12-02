# Features

Everything CodeQuest does, with a pointer to the code. The core judge and mentor are summarised in the [README](../README.md#what-it-does); this page covers the rest.

## The learning loop

```mermaid
flowchart TB
    A["Write code<br/>Monaco editor"]
    B["Judge every test<br/>one sandbox run per test"]
    C["Explain the failure<br/>plain words, your own variables"]
    D["Hint ladder<br/>Where → What → Teach → Blank"]
    E[("Mistake Memory and skill map<br/>runtime evidence, concept Elo")]
    F["Adapt<br/>debug mission, re-ranked missions, pre-flight check"]
    A --> B
    B -->|"failed"| C
    C --> D
    D -->|"try again"| A
    B -->|"every result"| E
    E -->|"a pattern repeats"| F
    F -->|"next mission"| A
```

The inner loop (write → judge → explain → hint) runs on every submission. The outer loop (memory → adapt) runs across missions.

**Deterministic first.** Verdicts, explanations, hint content, mistake detection, adaptation and skill tracking are computed by deterministic, unit-tested code. A model may only reword text that has already been checked, behind leak guards and a persisted spend cap, and each learner can switch AI off without losing a feature.

## Learning signals beyond pass/fail

| Signal | What it measures | Code |
|---|---|---|
| **Predict Before You Run** | Before the first submit, the learner predicts what *their own* code returns for one small input that is never a test. Prediction vs. actual vs. correct gives *aligned*, *slip*, *misconception*, *lucky* or *lost*, which separates "knew the answer" from "can read my own code" | `predict.py` |
| **Pass review** | After a pass, a bounded search runs inputs beyond the tests. A **fragile pass** (for example, counting brackets separately passes the tests but accepts `"([)]"`) keeps the solve but holds back half its skill credit. Mission rules such as *no `max()`* are enforced on the AST | `analysis/probe.py`, `analysis/rules.py` |
| **Debug Journey** | Replays every submission of an attempt as diffs with step labels (progress, regression, revert…), names the debugging style (methodical, exploratory, trial and error) and reports an Error Quotient adapted from Jadud (2006) | `journey.py` |
| **Growth analytics** | The portfolio shows hint-free and first-try trends, a struggle map, mistake lanes over time, tracing accuracy by concept and robust-solve counts | `insights.py` |

Design notes and sources: [MENTOR_ENGINE.md §10](MENTOR_ENGINE.md#10-learning-signals) and [research/learning-signals-evidence.md](research/learning-signals-evidence.md).

## More features

| Feature | What it does | Code |
|---|---|---|
| **LeetCode Companion** | Side-panel tutor on LeetCode: problem-aware chat, 3-level concept hints, approach check, code review with CodeQuest's detectors, explain / edge cases / complexity on demand. With Auto-log on, LeetCode submissions feed the same Mistake Memory. Off on contest pages. See [EXTENSION.md](EXTENSION.md) | `extension/`, `extension.py`, `companion_chat.py` |
| **Counterexample finder** | Hint 2 shows the smallest input where the learner's code goes wrong, found by enumerating small inputs in the sandbox. Every test input is excluded first | `analysis/probe.py` |
| **Debug missions** | 5 hand-written broken programs with a limit on how many lines may change | `content/challenges/debug_*.yaml` |
| **Sandbox Arena** (`/arena`) | Runs a fixed list of 8 hostile programs (file theft, network call, cloud-metadata access, shell, fork bomb, memory bomb, infinite loop, output flood) through the real runner. The endpoint accepts an index, never code | `arena.py` |
| **Guarded AI with a switch** | Optional rewording of hint 1 with a fact check, leak guard, persisted budget, circuit breaker and provider fallback (OpenAI → Gemini). Settings shows the provider, budget left, hints reworded and outputs blocked | `ai.py` |
| **Personal roadmap** (`/onboarding`, `/roadmap`) | Four questions (goal, deadline, hours a week, level) build a week-by-week plan over a 25-topic prerequisite graph, mixing CodeQuest missions with 184 LeetCode problems (links only). Recurring mistakes move drills to the front. Optional AI coach notes are checked for code, links and invented numbers | `roadmap.py`, `content/roadmap/` |
| **Syntax Warm-up** (`/typing`) | Code-typing trainer with 32 real Python snippets, picked for weak concepts and recurring syntax slips; drills from the learner's own passing code. Speed is computed on the server and implausible runs are rejected | `typing_drills.py`, `content/typing/` |
| **Portfolio** (`/u/<handle>`) | Shareable profile that leads with skills verified by hidden tests, then imports public Codeforces and LeetCode stats mapped onto the same concepts | `portfolio.py`, `insights.py` |
| **Demo learner "Priya"** | Her history (`content/demo/priya.json`) was produced by the real judge, and `test_demo_seed.py` re-judges it so it cannot drift. Her next off-by-one becomes recurring | `demo_seed.py` |
| **Your data** | Export everything stored about you as JSON, or delete your account | `GET /api/me/export`, `DELETE /api/me` |
| **Offline-friendly** | Monaco is self-hosted, every feature has template text, and the sandbox runs locally, so a local install needs no internet for the core loop | `frontend/scripts/copy-monaco.mjs` |
