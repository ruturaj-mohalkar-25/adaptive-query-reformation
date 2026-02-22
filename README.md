# Adaptive Query Reformulation

<p align="center">
  <img src="https://img.shields.io/badge/-DistilRoBERTa-000?&logo=huggingface"/>
  <img src="https://img.shields.io/badge/-T5--base-000?&logo=google"/>
  <img src="https://img.shields.io/badge/-Google_Trends-000?&logo=google"/>
  <img src="https://img.shields.io/badge/-Streamlit-000?&logo=streamlit"/>
  <img src="https://img.shields.io/badge/Accuracy-82.4%25-000"/>
</p>

An end-to-end NLP pipeline that **adaptively rewrites ambiguous queries** using real-time context from Google Trends. Unlike uniform rewriting approaches, the system classifies queries first — strong queries pass through directly, while weak queries get enriched with trending context before rewriting.

---

## Quick Start

```bash
# Clone and install
git clone https://github.com/ruturaj-mohalkar-25/adaptive-query-reformulation.git
cd adaptive-query-reformulation
pip install -r requirements.txt

# Run the app
streamlit run app.py
```

---

## How It Works

```
┌──────────────┐     ┌─────────────────────┐     ┌─────────────────┐
│  User Query  │────▶│  DistilRoBERTa      │────▶│  STRONG?        │───▶ Pass through
└──────────────┘     │  Classifier         │     └────────┬────────┘
                     └─────────────────────┘              │
                                                         │ WEAK
                                                         ▼
                     ┌─────────────────────┐     ┌─────────────────┐
                     │  T5 Rewriter        │◀────│  Google Trends  │
                     │  (Context-Aware)    │     │  Context        │
                     └──────────┬──────────┘     └─────────────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  Rewritten Queries  │
                     └─────────────────────┘
```

1. User types a query in the Streamlit app
2. **DistilRoBERTa classifier** labels query as `WEAK` or `STRONG`
3. If **WEAK**:
   - Fetch related terms from Google Trends via SerpApi
   - Pass context to T5 rewriter
   - Generate clearer, more specific query versions
4. If **STRONG**: Pass through as-is (already well-formed)

---

## Results

| Metric | Value |
|--------|-------|
| Classification Accuracy | **82.4%** |
| Precision | 86.7% |
| F1 Score | 0.83 |
| PR-AUC | 0.90 |
| Rewrites judged clearer (human eval) | **87%** |
| Retrieval precision improvement | **+22%** |
| Processing time reduction | **37%** |

### Rewriting Examples

| Original Query | Context | Rewritten Query |
|----------------|---------|-----------------|
| Tell me about Tesla | electric vehicles, stock price | What are the latest developments in Tesla electric vehicles and stock performance? |
| Who Microsoft Boss | CEO, Satya Nadella | Who is the current CEO of Microsoft and what is their background? |
| What about F1 race | schedule, standings | When is the next Formula 1 race and what is the current driver standings? |

---

## Project Structure

```
adaptive-query-reformulation/
│
├── app.py                        # Streamlit app (main entry point)
├── infer.py                      # Classifier inference
├── get_context_from_api.py       # Google Trends context via SerpApi
├── Trends.py                     # Trends helper functions
├── qw_strong_weak_classifier.py  # DistilRoBERTa training script
│
├── t5-query-rewriter-final/      # Fine-tuned T5 model
│   ├── config.json
│   ├── tokenizer.json
│   └── model.safetensors
│
├── output/distilroberta/         # Fine-tuned classifier
│   ├── config.json
│   ├── tokenizer.json
│   ├── model.safetensors
│   └── routing_threshold.json
│
└── docs/
    └── CSCI_544_Project_Report.pdf
```

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Classifier | DistilRoBERTa (fine-tuned) |
| Rewriter | T5-base (fine-tuned on CANARD + QReCC) |
| Context API | Google Trends via SerpApi |
| Frontend | Streamlit |
| Training | PyTorch, Hugging Face Transformers |

---

## Training Details

```yaml
Classifier (DistilRoBERTa):
  dataset: Query Well-Formedness (25,100 queries)
  epochs: 4
  batch_size: 32
  learning_rate: 2e-5
  loss: class-weighted cross-entropy

Rewriter (T5-base):
  dataset: CANARD + QReCC + synthetic context
  epochs: 3
  beam_size: 5
  max_length: 128
```

---

## References

- [Query Well-Formedness Dataset](https://aclanthology.org/D18-1080/) — Faruqui & Das, 2018
- [CANARD](https://aclanthology.org/D19-1245/) — Elgohary et al., 2019
- [QReCC](https://arxiv.org/abs/2010.04898) — Anantha et al., 2021