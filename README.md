# BedRock Tryouts

Experiments with Claude models on Amazon Bedrock, focused on prompt engineering and evaluation workflows.

## Contents

- `001_Prompt_Evals_complete.ipynb` — Notebook that runs a prompt evaluation loop against Claude on Bedrock. Generates solutions for tasks in `dataset.json`, then grades them with an LLM-as-judge.
- `dataset.json` — Evaluation dataset of AWS-themed tasks. Each entry has a `task`, a `format` (`regex`, `python`, or `json`), and `solution_criteria` used by the grader.

## Requirements

- Python 3.10+
- AWS credentials with Bedrock access in `us-west-2`
- Access to the model `us.anthropic.claude-haiku-4-5-20251001-v1:0`
- `boto3`

```bash
pip install boto3 jupyter
```

## Usage

```bash
aws configure   # or export AWS_PROFILE / AWS_REGION
jupyter lab 001_Prompt_Evals_complete.ipynb
```

Run the notebook top to bottom to execute the eval and inspect per-task scores.
