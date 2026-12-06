# Agent Orchestration Benchmark — 126 Live Runs Across 8 Models & 4 Providers

**Live Interactive Dashboard:** **[https://aattaran.github.io/agent-orchestration-bench/](https://aattaran.github.io/agent-orchestration-bench/)**

> **Core Question:** For autonomous coding fleets, which **Builder × Reviewer** permutation gives the best quality-to-cost & speed ratio? Does a built-in single-session **Orchestrator** mode (`Orchestrator (Neon)`) beat multi-model orchestration? Is **Top-Tier Builder + Cheap Reviewer** better than **Cheap Builder + Cross-Family Reviewer**?

---

## Executive Verdict (TL;DR)

1. **Cheap Builder + Cross-Family Reviewer beats Top-Tier Builder + Cheap Reviewer on BOTH speed and defect-catch depth.**
   - **`Flash → Sonnet`** (`1,313s`, **\$0.24** API + Claude sub) and **`Flash → Neon`** (`2,481s`, **\$0.25** API + Google sub, **6 real bugs caught**) beat **`Neon → Flash`** (`3,693s`, **2.8× slower**, only 2 bugs caught) across the 3 Heavy closed-loop tasks.
   - Top-tier builders (`Neon`, `Opus High`, `Astra`) did **not** eliminate subtle Heavy-task edge cases on pass@1 — they still triggered Round-2 fix cycles at the same rate (`2/3`), just 3–4× slower.
2. **Built-in `Orchestrator (Neon)` (`gemini-pro-orchestrator-neon`) lost both roles to our fleet orchestration:**
   - **As a reviewer (Stage 1):** worst of 7 models (`0/4` catches, slowest at `1,575s`).
   - **As a builder (Stage 2):** tied `Flash`, `Neon`, and `Opus High` at `63.4%` (`26/41`), no faster than standalone `Neon` (`3,569s` vs `3,549s`), while consuming **2.0× more tokens** (`3.70M` vs `1.82M`).
3. **Cross-family reviewers have genuinely orthogonal blind spots:**
   - Cheap **`DeepSeek Flash`** (\$0.05/review, fastest, 3/3 strict rubric adherence) caught multi-bug concurrency/retry defects (`C7`, `H3`) that `Sonnet` and `Neon` missed.
   - **`Claude Sonnet 5.5`** (`180s`) and **`Gemini 4 Neon`** (`521s`) caught subtle cross-platform environment traps (`C8` known desk miss) and state-reporting bugs (`H2`) that `Flash` missed.
4. **`Opus Max` (`effort=max`) is a builder escalation ceiling only — never a reviewer:**
   - **As a builder:** the **only** model to break past `45.5%` on Heavy tasks (`68.2%` Heavy / `75.6%` overall), **but** hit the `900s` timeout on `9/9` tasks (requires `≥1,800s` budget).
   - **As a reviewer:** timed out `5/9` times at `900s` and false-blocked the clean PASS control (`C9`).

---

## Stage 2 — Builder Pareto Frontier (8 Models × 9 Stratified Tasks = 72 Runs)

Each builder ran in an isolated, leak-free `git archive` single-commit checkout (zero future git history, zero remotes) and was graded automatically against **41 withheld hidden pytest assertions** across 3 Light (`L1–L3`), 3 Standard (`S1–S3`), and 3 Heavy (`H1–H3`) production engineering tasks.

![Stage 2 Builder Pareto Frontier](assets/stage2_pareto.svg)

![Stage 2 Hidden-Test Heatmap](assets/stage2_heatmap.svg)

| Model | Provider / Billing | All Hidden Tests | Heavy Tests | Timeouts (900s) | Avg / Task | Total Tokens | Cost |
|---|---|---:|---:|---:|---:|---:|---|
| **Claude Opus 5.5 Max** | Anthropic · Sub | **31/41 (75.6%)** | **15/22 (68.2%)** | 9/9 | 900s | — | Subscription |
| **Gemini 4 Hydrogen** | Google · Sub | **27/41 (65.9%)** | 10/22 (45.5%) | **0/9** | 315s | 2.15M | Subscription |
| **DeepSeek Flash** | DeepSeek · API | **26/41 (63.4%)** | 10/22 (45.5%) | **0/9** | **118s** | 16.98M | **\$0.26 total** (~\$0.03/task) |
| **Gemini 4 Neon** | Google · Sub | **26/41 (63.4%)** | 10/22 (45.5%) | **0/9** | 394s | **1.82M** | Subscription |
| **Orchestrator (Neon)** | Google · Sub | **26/41 (63.4%)** | 10/22 (45.5%) | **0/9** | 397s | 3.70M | Subscription *(2× Neon tok)* |
| **Claude Opus 5.5 High** | Anthropic · Sub | **26/41 (63.4%)** | 10/22 (45.5%) | 1/9 | 484s | 10.15M | Subscription (~\$7.32 ref) |
| **GPT-6.2 Astra** | OpenAI · Sub | 25/42 (59.5%) | 10/22 (45.5%) | **0/9** | 177s | 10.09M | Subscription |
| **Claude Sonnet 5.5 High** | Anthropic · Sub | 25/42 (59.5%) | 10/22 (45.5%) | 3/9 | 438s | 5.62M | Subscription (~\$3.34 ref) |

---

## Stage 1 — Reviewer Replay & Orthogonal Blind Spots (42 Runs)

Replayed against frozen historical review prompts with ground-truth defects (`C1–C8` real `FAIL`s including known desk miss `C8`; `C9` clean `PASS` control).

![Stage 1 Reviewer Orthogonal Blind Spots](assets/stage1_reviewers.svg)

---

## Stage 3 — Closed-Loop Builder × Reviewer Matrix (12 Trials on Heavy Tasks)

Reused the saved Round-1 patches on all 3 Heavy tasks (`H1–H3`) through a full `Build₁ → Review₁ → (if FAIL) Fix₂` loop across 4 core archetypes.

![Stage 3 Closed-Loop Permutation Matrix](assets/stage3_closed_loop.svg)

| Permutation (`Builder → Reviewer`) | Archetype | Caught `FAIL` | Audited Real Bugs Caught | End-to-End Wall Time | Metered API USD |
|---|---|---:|---:|---:|---:|
| **`Flash → Sonnet`** | Cheap + Claude | 2/3 | **3 real bugs** *(51–75s reviews)* | **1,313s** *(fastest)* | **\$0.24** (+ Claude sub) |
| **`Flash → Flash`** | Cheap + Cheap | 2/3 | **3 real bugs** *(missed `H2`)* | **1,378s** | **\$0.34** |
| **`Flash → Neon`** | Cheap + Google Top | 2/3 | **6 real bugs** *(deepest review)* | 2,481s | **\$0.25** (+ Google sub) |
| **`Neon → Flash`** | Top + Cheap | 2/3 | **2 real bugs** *(480–640s slow fixes)* | **3,693s** *(2.8× slower)* | **\$0.14** (+ Google sub) |

---

## Recommended Production Routing Blueprint

| Task Tier | Builder | Reviewer | Escalation |
|---|---|---|---|
| **Light & Standard** | `DeepSeek Flash` (\$0.03, ~118s) or `Gemini 4 Hydrogen` (Sub) | `DeepSeek Flash` (\$0.05) | — |
| **Heavy (Best ROI)** | `DeepSeek Flash` (or `Hydrogen`) | Cross-family: `Claude Sonnet 5.5 High` (fast 51–180s) or `Gemini 4 Neon High` (deepest on state/security invariants) | `Claude Opus 5.5 Max` builder (**≥1,800s timeout**) only if Round 2 still fails |
| **Avoid in Fleet** | `Orchestrator (Neon)` (2× tokens vs Neon, zero gain) | `Orchestrator (Neon)` (`0/4`), `Opus Max` (`5/9` TOUT + false block) | — |

---

## Dataset & Methodology

- **Sanitized aggregate data:** [`data/benchmark.json`](data/benchmark.json), [`data/stage2_builders.csv`](data/stage2_builders.csv), [`data/stage3_closed_loop.csv`](data/stage3_closed_loop.csv)
- **Zero private code:** All task and commit identifiers are anonymized; no raw diffs, source files, transcripts, or local paths are included.
- **Same-window interleaving:** Models were interleaved per task/commit (`--parallel 3..4`) so provider latency windows affected all models equally.
- **Anti-leakage:** Every Stage 2 & Stage 3 workspace was created via `git archive <parent>` into a single-commit disposable temp repo with zero remotes and zero access to withheld hidden pytest suites.

---

## Run Multi-Model Loops Yourself & Follow Future Benchmarks

- **Zero-API multi-model orchestration:** [subagents-mcp](https://github.com/aattaran/subagents-mcp) — connect DeepSeek/Qwen/GLM (Ollama), Kimi Code, Google Gemini, ChatGPT Codex, and Claude inside Claude Code and `claude.ai` using your existing subscriptions (`$0` API billing).
- **Cheap API builder backend:** [deepclaude](https://github.com/aattaran/deepclaude) (★2,200+) — run Claude Code's autonomous agent loop on DeepSeek or OpenRouter.
- **Engineering write-up:** [Full breakdown on zoops.dev](https://zoops.dev/blog/agent-orchestration-bench)
- **Newsletter (architecture teardowns, benchmarks & new open-source drops):** [Subscribe on Substack](https://alizoops.substack.com)
- **Author:** Ali Attaran ([@aattaran](https://github.com/aattaran) · [zoops.dev](https://zoops.dev) · `ali@zoops.dev`)
