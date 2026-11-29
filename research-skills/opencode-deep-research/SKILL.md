---
name: web-search-deep
description: >
  Thorough web-based Deep Research protocol. Iterative multi-phase search
  with cheap parallel workers and high-quality synthesis models.
  Planning → Parallel Search → Intermediate Synthesis → Feedback Loop →
  Final Report. Fully self-contained within OpenCode.
  Use when: (1) systematic technical survey, (2) competitive analysis,
  (3) multi-source evidence collection, (4) web-based literature review,
  (5) complex problem investigation requiring iteration.
license: MIT
compatibility: opencode
metadata:
  category: research
  workflow: deep-research
---

# Web Search Deep: Thorough Web Research Protocol

**Purpose:** Conduct exhaustive, multi-phase web research entirely within
OpenCode. Iterative search with feedback loops ensures high coverage and
quality. OpenCode produces the final report.

**Architecture:**
```
Orchestrator (build / default model)
  │
  ├─ Skill: web-search-deep
  ├─ Phase 1: Planning (opencode-go/kimi-k2.6 or default)
  ├─ Phase 2: Parallel Search (opencode-go/deepseek-v4-flash × N workers via Task tool)
  ├─ Phase 3: Intermediate Synthesis (opencode-go/kimi-k2.6)
  ├─ Phase 4: Feedback Loop (opencode-go/deepseek-v4-flash + opencode-go/kimi-k2.6 analysis)
  │     └─ Repeat min 5, target ~10, no hard upper limit
  └─ Phase 5: Final Synthesis (opencode-go/kimi-k2.6)
        └─ Minimum 10,000 character report
```

> **Provider IDs.** All model references in this skill use the `opencode-go/`
> provider prefix as confirmed via `opencode models`. If your environment
> exposes the same models under different provider IDs (e.g. `opencode/` or
> `anthropic/`), update the `model:` field in
> `agents/web-search-worker.md` and the model references in each phase
> description below.

---

## OpenCode Configuration

### Required Tools

This skill requires the following native OpenCode tools (no MCP server needed):

- `websearch` — Search engine query
- `webfetch` — URL content retrieval
- `task` — Parallel subagent execution

### Web Search Worker Subagent

The subagent definition is bundled at `agents/web-search-worker.md` in this skill's repository.
Copy it to `~/.config/opencode/agents/web-search-worker.md` before use.

If you want to use a different model for the worker, edit the `model` field in `web-search-worker.md`.

### Architecture

```
Orchestrator ──Task tool (parallel)──→ web-search-worker × N
  │                                      │
  ├─ web-search-deep skill             ├─ opencode-go/deepseek-v4-flash
  ├─ high-capability model               ├─ websearch + webfetch only
  └─ orchestrates phases & synthesizes   └─ no file edit, no bash
```

When the user requests deep research, the Orchestrator loads `web-search-deep` skill and launches multiple `web-search-worker` subagents in parallel for each research cycle.

---

## Phase 1: Planning

**Model:** `opencode-go/kimi-k2.6` or default (high-capability)

**Goal:** Design the investigation before spending search tokens.

**Process:**
1. Analyze the user's topic and intent
2. Design 5-10 search queries for parallel execution
3. Define expected source types and deliverable format
4. Set success criteria

**Output:**
- Query set (must-have / nice-to-have / reference)
- Expected source types (official / academic / community / news)
- Deliverable format (comparison table / timeline / taxonomy / etc.)
- Success criteria

---

## Phase 2: Parallel Search

**Model:** `opencode-go/deepseek-v4-flash` via `web-search-worker` subagents

**Tool:** `task` (parallel execution)

**Execution:**

The Orchestrator MUST launch multiple `web-search-worker` subagents in **parallel** using the `task` tool in a single turn.

**Example parallel invocation:**

```
task(
  description: "Search commercial WiFi sensing products",
  subagent_type: "web-search-worker",
  prompt: "Search for commercial WiFi sensing products for human activity recognition. Return structured raw results."
) + task(
  description: "Search 802.11bf standard status",
  subagent_type: "web-search-worker",
  prompt: "Search for 802.11bf standardization status and timeline. Return structured raw results."
) + task(
  description: "Search WiFi sensing startups",
  subagent_type: "web-search-worker",
  prompt: "Search for WiFi sensing startup companies and funding. Return structured raw results."
)
```

**Parallelization rules:**
- All Phase 2 queries launched in a single parallel batch
- Each worker runs independently on `opencode-go/deepseek-v4-flash`
- Wait for ALL workers to return before Phase 3
- If 10+ queries, split into batches of 5 parallel workers

**Worker output:** Structured raw data (titles, URLs, snippets, full_text)

---

## Phase 3: Intermediate Synthesis

**Model:** `opencode-go/kimi-k2.6` (high-capability)

**Goal:** Turn raw data into structured knowledge and identify gaps.

**Process:**
1. Deduplicate across all worker results
2. Categorize by source reliability (official > academic > community > blog)
3. Extract key claims and map them to evidence
4. **Gap analysis:** What do we know? What is still missing?
5. Generate follow-up queries for Phase 4

**Output:**
- Intermediate report (structured)
- List of follow-up queries
- Confidence assessment per claim

---

## Phase 4: Feedback Loop

**Model:** `opencode-go/deepseek-v4-flash` (workers) + `opencode-go/kimi-k2.6` (analysis)

### Loop Design

Each cycle consists of:

1. **Loop Analysis** (`opencode-go/kimi-k2.6`)
   - Review accumulated data from all previous cycles
   - Evaluate: What gaps remain? What contradictions exist? What angles unexplored?
   - Decide: Continue (new queries) or finalize?
   - Output: Decision document + next-cycle query set

2. **Parallel Search** (`opencode-go/deepseek-v4-flash` workers)
   - Execute new queries from analysis **in parallel** using `task` tool with `subagent_type="web-search-worker"`
   - Same tool parameters as Phase 2

3. **Accumulation**
   - New results appended to global research corpus
   - Loop count incremented

### Loop Count Policy

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| **Minimum loops** | **5** | Ensure thoroughness; shallow research is worse than no research |
| **Target loops** | **~10** | Average depth for comprehensive coverage |
| **Upper limit** | **None** | Continues until Loop Analysis decides "no more gaps worth pursuing" |
| **Forced termination** | After loop 15, escalate to user for decision | Prevent runaway infinite loops |

**Important:** Even if gaps seem filled at loop 3-4, the Orchestrator MUST continue to loop 5 minimum. Quality emerges from persistence.

---

## Phase 5: Final Synthesis

**Model:** `opencode-go/kimi-k2.6` (high-capability)

**Goal:** Produce the definitive final report.

**Inputs:** All raw data (all Phase 2 + 4 cycles) + all intermediate analyses (all Phase 3 cycles)

**Requirements:**
- **Minimum length: 10,000 characters** (Japanese) or 7,000 words (English)
- If content insufficient, trigger additional loops before finalization
- The Executive Summary is a short abstract of the full report, NOT a one-page
  standalone document; treat it as a TL;DR for the 10k-char deliverable.

**Output structure:**
1. Executive Summary (TL;DR, ~300-500 chars)
2. Background / Context
3. Key Findings (with evidence mapping)
4. Detailed Analysis by sub-topic
5. Comparison / Evaluation matrices
6. Gaps and Limitations of this research
7. Recommendations / Future Directions
8. Complete source list with URLs
9. Appendix: Raw search queries used per cycle

---

## Model Cost Rationale

| Phase | Model | Why |
|-------|-------|-----|
| Planning | High-capability | Requires reasoning to design good queries |
| Search | Cheap (parallel) | Pattern matching + fetch; scale beats smarts |
| Intermediate | High-capability | Requires abstraction to find gaps |
| Re-Search | Cheap (parallel) | Same as Phase 2 |
| Final | High-capability | Requires best reasoning for synthesis |

**Total cost estimate:** $0.02-0.10 per deep research topic (mostly cheap-model searches). With 5-10+ loops, cost increases but remains within budget.

---

## Triggering a Deep Research

```bash
opencode run "Conduct deep research on:
'The current state of WiFi sensing for human activity recognition'
Follow the web-search-deep protocol. Produce a final report."
```

OpenCode automatically:
1. Loads this skill
2. Planning (default model)
3. Spawns parallel workers via Task tool (cheap model)
4. Intermediate synthesis (default model)
5. Feedback loop if needed
6. Final report (default model)

---

## Notes

- **This takes time.** Plan for several minutes; loop count drives duration.
- **Fully self-contained in OpenCode.**
- **Raw data is preserved.** Intermediate worker results are kept in the
  conversation log; re-run with `--print` or `opencode export <session>` to
  review raw search/fetch traces for a given run.
