# SMM Experiments: Empirical Reducibility of LLM Multi-Agent Systems

Experiments for "Shared Mental Models for LLM Teams" (Biswas).

## Quick Start

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env and add your OpenAI API key
```

## Running

```bash
# Test with 3 problems first
python -m experiments.exp1_benchmark.run --num_problems 3

# Full run
python -m experiments.exp1_benchmark.run --num_problems 20
python -m experiments.exp2_planning.run --num_scenarios 20

# Analyze
python analyze_results.py
```

## Design

See `EXPERIMENT_SPEC.md` for the full experimental specification.
