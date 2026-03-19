# EXPERIMENT SPECIFICATION (v2)
# Shared Mental Models for LLM Teams — Empirical Reducibility Experiments
# Author: Upasana Biswas
# For use with: Claude Code in VS Code

## OVERVIEW

This project empirically validates Theorem 1 from "Shared Mental Models for LLM Teams" — the claim that LLM multi-agent systems coordinating through shared communication channels are informationally reducible to a single agent.

We test three dominant multi-agent dialogue frameworks (MetaGPT, AutoGen, ChatDev) by reimplementing their coordination patterns and comparing them against a single-agent baseline on HumanEval — the coding benchmark these frameworks report results on.

We also run a controlled planning experiment to test reducibility when agents receive different information packets through a shared channel.

### The Paper's Narrative

1. Multi-agent dialogue systems (AutoGen, MetaGPT, CAMEL, ChatDev) are informationally reducible to a single agent (Theorem 1). Experiments 1 and 2 confirm this empirically.
2. The field's own trajectory confirms this — frontier coding agents (OpenHands, SWE-agent, Devin, Claude Code) are already single-agent with tool use, outperforming multi-agent dialogue systems on SWE-Bench.
3. But this does NOT mean multi-agent systems are useless — it means they've been tested in the wrong domain. In domains with genuine partial observability and physical irreducibility (search and rescue), you actually need multiple agents.
4. For those domains, you need Shared Mental Models (Experiment 3, separate project).

---

## TECHNICAL SETUP

- **Language**: Python 3.10+
- **LLM API**: OpenAI (GPT-4o-mini) via the `openai` Python package
- **API key**: Loaded from `.env` file via `python-dotenv`
- **Model**: `gpt-4o-mini` with `temperature=0.0` for reproducibility
- **Why GPT-4o-mini**: AutoGen defaults to GPT-4. MetaGPT reports results with GPT-4. GPT-4o-mini is the current cost-efficient model in the GPT-4 family, widely used in recent multi-agent work (including OneFlow, Xu et al. 2026). Using the same model family ensures fair comparison.
- **Dependencies**: openai, pandas, numpy, matplotlib, seaborn, scipy, tqdm, python-dotenv

---

## EXPERIMENT 1: BENCHMARK REDUCIBILITY (HumanEval)

### Purpose

Show that on HumanEval — the benchmark MetaGPT claims SOTA on — a single agent matches or outperforms multi-agent dialogue setups. Empirical confirmation of Theorem 1.

### Dataset

20 problems from HumanEval. Python function-generation tasks with test cases. Evaluation is Pass@1: does the generated code pass ALL test cases?

Load from `human_eval` package (`pip install human-eval`) or download from https://github.com/openai/human-eval. Select 20 problems spanning difficulty. Hardcode problem IDs for reproducibility.

### Conditions

We reimplement the COORDINATION PATTERN of each framework — not the framework itself. This isolates the variable: does the multi-agent information structure help?

**Condition A: MetaGPT Pattern (Sequential SOP Pipeline)**
Based on Hong et al. (2024). Fixed roles in sequential pipeline, structured artifact passing.
- Stage 1: "Product Manager" — requirements analysis (edge cases, types, constraints)
- Stage 2: "Architect" — reads requirements, produces design (algorithm, data structures)
- Stage 3: "Engineer" — reads requirements + design, writes Python code
- Key properties: sequential, structured output, one-pass pipeline, no back-and-forth
- All info flows through shared artifact store (reducible by Theorem 1)
- LLM calls per problem: 3

**Condition B: AutoGen Pattern (Assistant + UserProxy)**
Based on Wu et al. (2023). Assistant writes code, proxy reviews, iterative refinement.
- "Assistant" receives problem, writes code
- "UserProxy" reviews code for correctness, reports issues
- If issues found, assistant revises. Max 3 rounds.
- Key properties: shared conversation thread, iterative refinement
- LLM calls per problem: 2-6

**Condition C: ChatDev Pattern (Chat Chain with Role-Playing Phases)**
Based on Qian et al. (2023). Chat chain with sequential phases, inception prompting.
- Phase 1 (Design): "CEO" + "CTO" discuss requirements (2 exchanges, 4 calls)
- Phase 2 (Coding): "CTO" + "Programmer" discuss implementation (2 exchanges, 4 calls)
- Phase 3 (Testing): "Programmer" + "Tester" review code (1-2 exchanges, 2-4 calls)
- Key properties: chat chain, inception prompting, communicative dehallucination
- LLM calls per problem: 8-12

**Condition D: Single Agent (Theorem 1 Construction A*)**
One agent, combined role knowledge, same model.
- Analyzes requirements, designs approach, writes code, self-reviews
- LLM calls per problem: 1-2

### Evaluation

**Pass@1**: Run generated code against HumanEval test cases in subprocess with 10s timeout. NEVER use exec() in main process.

**Additional metrics**: tokens used, API calls, cost, token efficiency ratio.

**Code extraction**: Look for ```python blocks, fallback to `def function_name(` pattern.

### Analysis
- Table: Pass@1, avg tokens, avg cost per condition
- Bar chart: Pass@1 by condition
- McNemar's test: each multi-agent condition vs single-agent
- Token efficiency ratio plot
- Full conversation traces logged for qualitative analysis

---

## EXPERIMENT 2: CONTROLLED REDUCIBILITY (Collaborative Planning)

### Purpose

Test reducibility when agents receive DIFFERENT information packets through a shared channel. Single agent receiving BOTH packets should match or exceed plan quality.

### Task Design

20 trip-planning scenarios with split information:

**Packet A (Budget Analyst)**: total budget, cost constraints, dietary restrictions, number of travelers
**Packet B (Logistics Planner)**: dates/duration, transport options with costs, must-visit locations, time constraints
**Shared context**: destination city, general goal

Generate 20 diverse scenarios varying budget ($1500-$5000), duration (3-7 days), constraints (2-5 per packet), destinations (Tokyo, Paris, NYC, Rome, Bangkok, Barcelona, London, Sydney, Mexico City, Istanbul).

### Conditions

**Condition A: Two-Agent Dialogue** — Agent A gets Packet A, Agent B gets Packet B, shared context for both. Max 4 exchanges each (8 calls). Full dialogue history shared.

**Condition B: Single Agent** — gets BOTH packets + shared context. 1-2 calls.

### Metrics

1. **Constraint satisfaction**: LLM-as-judge evaluates each constraint as met/not met. JSON output.
2. **Information transfer completeness**: do all values from both packets appear in plan?
3. **Plan completeness**: does plan cover all days with accommodation/transport/activities?
4. **Token usage and cost**

---

## PROJECT STRUCTURE

```
smm-experiments/
├── README.md
├── EXPERIMENT_SPEC.md
├── CLAUDE_CODE_INSTRUCTIONS.md
├── requirements.txt
├── .env.example
├── .gitignore
├── run_all.py
├── analyze_results.py
├── utils/
│   ├── __init__.py
│   ├── llm_client.py
│   ├── code_extraction.py
│   ├── code_execution.py
│   └── logging_utils.py
├── data/
│   ├── __init__.py
│   ├── humaneval_problems.py
│   └── planning_scenarios.py
├── experiments/
│   ├── __init__.py
│   ├── exp1_benchmark/
│   │   ├── __init__.py
│   │   ├── metagpt_pattern.py
│   │   ├── autogen_pattern.py
│   │   ├── chatdev_pattern.py
│   │   ├── single_agent.py
│   │   └── run.py
│   └── exp2_planning/
│       ├── __init__.py
│       ├── two_agent.py
│       ├── single_agent.py
│       ├── judge.py
│       └── run.py
├── results/
│   ├── exp1/
│   └── exp2/
└── configs/
    └── prompts.py
```

---

## PROMPTS

All in configs/prompts.py. Starting versions below — Claude Code should refine during testing.

### MetaGPT Pattern
- PM: "You are a Product Manager. Given a function signature and docstring, produce structured requirements: what it does, input/output types, edge cases, examples."
- Architect: "You are a Software Architect. Given requirements, produce technical design: algorithm choice, data structures, step-by-step approach."
- Engineer: "You are a Software Engineer. Given requirements and design, implement the Python function. Return ONLY code in a ```python block."

### AutoGen Pattern
- Assistant: "You are a Python programming assistant. Write code in ```python blocks. Fix issues if the reviewer finds them."
- UserProxy: "You are a code reviewer. Check correctness, edge cases, bugs. Say APPROVED if correct, otherwise explain issues."

### ChatDev Pattern
- CEO: "You are the CEO. Discuss the programming task with the CTO. Ask clarifying questions about the approach."
- CTO: "You are the CTO. Discuss requirements with CEO, then direct the Programmer. Confirm understanding before proposing solutions."
- Programmer: "You are a Programmer. Implement based on CTO's direction. Code in ```python blocks. Fix bugs the Tester finds."
- Tester: "You are a Tester. Review code against spec and edge cases. Say ALL TESTS PASS if correct, otherwise explain bugs."

### Single Agent
- "You are an expert Python programmer. Analyze requirements, identify edge cases, design your approach, implement, self-review, fix issues. Return final code in ```python block."

### Planning Prompts
- Budget Analyst, Logistics Planner, Single Planner, Judge — see detailed versions in the full spec discussion.

---

## EXPECTED COST

Exp 1: ~370 API calls, ~$2-5
Exp 2: ~230 API calls, ~$1-3
Total: ~$3-8

---

## WHAT SUCCESS LOOKS LIKE

**Experiment 1**: Single agent Pass@1 >= multi-agent. Single agent uses 3-10x fewer tokens. ChatDev uses most tokens with no accuracy gain.

**Experiment 2**: Single agent constraint satisfaction >= two-agent. Information transfer complete but costly through dialogue.

**Paper sentence**: "Across all three multi-agent coordination patterns, the single-agent construction from Theorem 1 matches or exceeds performance while using N-fold fewer tokens, confirming informational reducibility in practice. This finding is independently corroborated by the field's convergence on single-agent tool-use architectures (OpenHands, SWE-agent) for frontier coding tasks."
