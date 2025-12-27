# llm-sentiment-feature-engineering

A production-style Python pipeline that uses an LLM (OpenAI-compatible or Gemini) to label sentiment from text columns, with batching, caching, retries, and a CLI to generate ML-ready features.

This repo demonstrates a practical pattern used in modern ML systems:

**LLM-as-a-feature-generator** → turn unstructured text (e.g., product reviews) into structured labels (e.g., `Positive/Neutral/Negative`) that you can use in downstream models.

## What you get

- ✅ **CLI** to label a CSV column and output an enriched dataset
- ✅ **Batching** to reduce API calls and cost
- ✅ **Caching** (hash-based) so repeated runs are fast/cheap
- ✅ **Retries + backoff** for robustness
- ✅ **Strict JSON output** to keep labels stable for ML pipelines
- ✅ Provider support:
  - **OpenAI-compatible Chat Completions** (works with many hosted endpoints)
  - **Google Gemini** (Generative Language API)

> Note: This project does **not** scrape private content or bypass platform protections.
> It only calls LLM APIs you have access to, using your API keys.

---

## Folder structure

```
.
├─ src/llm_sentiment_pipeline/
│  ├─ featurizer.py
│  ├─ cli.py
│  ├─ providers/
│  │  ├─ base.py
│  │  ├─ openai_compat.py
│  │  └─ gemini.py
│  └─ utils.py
├─ examples/
│  ├─ sample_reviews.csv
│  └─ sample_run.sh
├─ tests/
├─ requirements.txt
├─ pyproject.toml
└─ LICENSE
```

---

## Quickstart

### 1) Install

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate

pip install -r requirements.txt
pip install -e .
```

### 2) Set environment variables

Create a `.env` file (or export these in your shell):

#### Option A: OpenAI-compatible endpoint

```ini
LLM_PROVIDER=openai_compat
LLM_API_KEY=YOUR_API_KEY
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL=gpt-4o-mini
```

#### Option B: Gemini

```ini
LLM_PROVIDER=gemini
LLM_API_KEY=YOUR_GEMINI_KEY
LLM_MODEL=gemini-1.5-flash
```

### 3) Run the CLI

```bash
llm-sentiment label \
  --input examples/sample_reviews.csv \
  --text-col review \
  --output out_with_sentiment.csv
```

The output will include a new column: `sentiment_label`.

---

## Notes on using this in real projects

- For large datasets, run in batches and consider a **hybrid strategy**:
  - cheap local model for most rows
  - LLM only for uncertain cases
- Always keep a small **human-labeled validation set** to estimate noise and drift.
- Store metadata (provider, model, prompt version) so results are reproducible.

---

## License

MIT License. See [LICENSE](LICENSE).
