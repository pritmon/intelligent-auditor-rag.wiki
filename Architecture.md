# System Architecture 🏗️

The Intelligent Auditor uses a modular **Hybrid-RAG** architecture to ensure maximum retrieval precision and generation quality.

### 1. Ingestion Layer
Processes raw PDFs using `llama-index` and `pypdf`. It creates intelligent chunks with metadata (page numbers) to ensure grounding.

### 2. Search & Retrieval (Hybrid)
- **Vector Search (FAISS)**: Finds meaning and semantic similarity.
- **BM25 Search**: Matches exact keywords and specialized financial terms.
- **RRF (Reciprocal Rank Fusion)**: Merges both results for the ultimate top-k set.

### 3. Reranking Layer
Uses a **Cross-Encoder** to perform a "second opinion" check on retrieved chunks, filtering out low-relevance noise.

### 4. Generation Layer
Grounded prompting with **GPT-4o**, using a temperature of 0 to ensure deterministic, fact-based answers.

---
[Back to Home](Home)