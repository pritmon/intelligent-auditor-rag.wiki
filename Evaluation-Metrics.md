# Evaluation & Quality (RAGAS) 📊

We use the **RAGAS (RAG Assessment)** framework to mathematically prove the quality of our Auditor.

### Key Metrics
- **Faithfulness**: Measures if the answer is derived *only* from the context. (Goal: >0.90)
- **Answer Relevance**: Measures if the answer directly addresses the user's specific question.
- **Context Precision**: Measures how well the search engine prioritized the correct information.

### Running Evaluations
To run the evaluation script locally:
```bash
python3 tests/eval_ragas.py
```

---
[Back to Home](Home)