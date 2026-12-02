# Problem statement E-02 and how CodeQuest covers it

CodeQuest AI was built by a team of three at the **Vortexa Hackathon 2026**, Domain 5 (AI-Powered Education & Learning Technology), for problem statement **E-02: "CodeQuest AI: AI Coding Mentor & Debugging Missions"**. The organiser, format and results are not recorded in this repository ([`pm/01_hackathon_brief.md`](pm/01_hackathon_brief.md) lists them as TBD). The commit history runs from 10:10 to 20:42 IST on 11 Oct 2026.

The raw brief is in [`problem-statement`](../problem-statement) at the repository root. In short, it asks for:

- a practice environment for one language, with challenges at increasing difficulty, each with a description, starter code, visible tests and hidden tests;
- learner code executed only in a restricted environment (a constrained local runner is acceptable; unrestricted execution is not);
- a separate outcome for each test (passed, wrong output, runtime error, timeout), without revealing hidden tests;
- plain-language explanations of failures;
- progressive hints, each more specific, none revealing the solution, including AI-generated hints;
- detection of recurring mistakes, adaptation of future challenges to them, and tracking of demonstrated skills by concept.

## Requirement → code → test

| # | Requirement | How CodeQuest meets it | Code | Verified by |
|---|---|---|---|---|
| R1 | One language, increasing difficulty | Python. 20 missions over tiers 1–5, from loops up to binary search, sliding window, recursion and stacks. Each tier maps to an Elo difficulty | `content/challenges/`, `learner.py` | `test_tiers_and_debug_missions_cover_the_ladder` |
| R2 | Description, starter code, visible and hidden tests | Schema-validated YAML: at least 3 visible and 4 hidden tests per mission; reference solutions must pass every test and starters must not | `content.py` | `test_missions_load`, `test_references_pass_all_tests`, `test_starter_code_does_not_already_pass` |
| R3 | Restricted execution | One fresh Docker container per test: `--network none`, read-only root, non-root, all capabilities dropped, 256 MB memory, 32 PIDs, CPU and file limits. A constrained local runner is the labelled fallback | `sandbox/runner.py`, `sandbox/harness.py`, `runner/Dockerfile` | `test_sandbox.py` (19 tests); Arena 8/8 with Docker, recorded in [SECURITY.md §3](SECURITY.md#3-verified-the-sandbox-arena) |
| R4 | Each test reported separately | Each test runs in its own process and gets exactly one of the four verdicts, with subtypes (blocked, memory limit, syntax, output limit) | `judge.py` | `test_judge.py` |
| R5 | Never reveal hidden tests | Hidden outcomes carry only index, verdict and a coarse category. Inputs, outputs, messages and locals are never captured or are erased before storage. Counterexamples and prediction prompts exclude every test input | `judge.TestOutcome.public`, `analysis/probe.py` | `test_public_view_has_no_secrets`, `test_prompts_never_reuse_a_test_input` |
| R6 | Plain-language explanations | Templates: what happened → where → evidence (the learner's variables at the crash) → a guiding question. Wrong answers are classified by shape ("missing the last element", "printed instead of returned") | `analysis/explain.py`, `analysis/shape.py` | `test_judge.py`, `test_mentor.py` |
| R7 | Progressive hints that never reveal the solution, AI included | Up to four levels (Where → What, with a generated counterexample → Teach, on a different example → the learner's own line with one blank); three when the reference is very short. Unlocking needs a changed resubmission or a 45 s wait. A leak guard checks all shown hints together against every reference solution. AI may reword only hint 1 and must pass the same guard | `hints.py`, `ai.py` | `test_mentor.py` (25), `test_ai.py` (17) |
| R8 | Detect recurring mistakes | 8 AST detectors plus syntax classes. A mistake is recorded on an unambiguous runtime signal or when static and runtime evidence agree. Memory decays; a mistake is recurring when its strength is ≥ 1.5 and it appeared in 2 of the last 5 attempts | `analysis/detectors.py`, `judge.fuse_mistakes`, `learner.py` | `test_judge.py`, `test_mentor.py` |
| R9 | Adapt future challenges | A matching debug mission is assigned, next missions are re-ranked toward the trap, and a pre-flight check is shown before the next submit | `service._adaptation`, `learner.next_up` | `test_api.py`, `test_mentor.py` |
| R10 | Track skills by concept | Elo per concept (primary 0.7 / secondary 0.3), credited by hints used; mastery needs a predicted success of at least 70 % and 2 verified solves. A fragile pass (one that fails a search beyond the tests) holds back half its credit | `learner.py`, `analysis/probe.py`, `service.py` | `test_mentor.py`, `test_signals_api.py` |

Test counts per file are listed in [TESTING.md](TESTING.md). Details of each mechanism: [MENTOR_ENGINE.md](MENTOR_ENGINE.md) and [SECURITY.md](SECURITY.md).
