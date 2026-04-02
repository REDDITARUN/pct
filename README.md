# pct

CUDA/PyTorch training scripts for:

- `train_gpt.py`: autoresearch baseline GPT training
- `train_pct.py`: predictive-coding transformer training
- `prepare.py`: dataset download and tokenizer preparation

## Setup

```bash
uv sync
uv run prepare.py --num-shards 10
```

## Train

```bash
uv run train_gpt.py
uv run train_pct.py
```
