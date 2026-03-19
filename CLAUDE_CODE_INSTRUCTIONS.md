# CLAUDE CODE INSTRUCTIONS

## First prompt to Claude Code:

"Read EXPERIMENT_SPEC.md in this project. It contains the full specification for two experiments testing informational reducibility of LLM multi-agent systems. Implement the project following the spec. Start with utils/, then configs/prompts.py, then data/, then Experiment 1 (exp1_benchmark). Each condition (MetaGPT pattern, AutoGen pattern, ChatDev pattern, single agent) should be in its own file. Test with --num_problems 3 before the full run. Then implement Experiment 2."

## Key decisions already made:
- Model: GPT-4o-mini via OpenAI API
- Temperature: 0.0
- Benchmark: HumanEval (20 problems, Pass@1 metric)
- Conditions: reimplemented coordination patterns (NOT the actual frameworks)
- Code execution: subprocess with timeout, NEVER exec() in main process
- Planning judge: GPT-4o-mini LLM-as-judge with JSON output
- Error handling: retry 3x, never crash on one problem

## Implementation order:
1. utils/llm_client.py — OpenAI wrapper with token tracking
2. utils/code_extraction.py — extract Python from LLM responses
3. utils/code_execution.py — sandboxed execution for HumanEval
4. utils/logging_utils.py — result saving
5. configs/prompts.py — all system prompts
6. data/humaneval_problems.py — 20 selected problems with test cases
7. experiments/exp1_benchmark/metagpt_pattern.py
8. experiments/exp1_benchmark/autogen_pattern.py
9. experiments/exp1_benchmark/chatdev_pattern.py
10. experiments/exp1_benchmark/single_agent.py
11. experiments/exp1_benchmark/run.py
12. TEST: python -m experiments.exp1_benchmark.run --num_problems 3
13. data/planning_scenarios.py
14. experiments/exp2_planning/ (all files)
15. TEST: python -m experiments.exp2_planning.run --num_scenarios 3
16. analyze_results.py — tables, charts, statistical tests
17. run_all.py

## After experiments run, analyze with:

"Analyze results in results/exp1/ and results/exp2/. Generate:
1. Summary table: Pass@1, tokens, cost across conditions
2. Bar chart of Pass@1 by condition
3. Bar chart of constraint satisfaction by condition
4. Token efficiency ratio (multi-agent / single-agent)
5. McNemar's test for accuracy differences
Save to results/"
