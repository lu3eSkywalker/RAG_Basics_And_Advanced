# RAG Basics And Advanced

A hands-on, notebook-first introduction to **Retrieval-Augmented Generation (RAG)**, built from first principles and extended into advanced retrieval and context-engineering techniques.

## What's inside

The repository contains three Jupyter notebooks that walk through RAG step by step:

| Notebook | Focus |
|---|---|
| `RAG_Basics-1.ipynb` | RAG from first principles: setup, document loading, chunking, naive RAG, hybrid search (semantic + BM25), contextual retrieval, reranking, side-by-side comparison |
| `RAG_Basics-2.ipynb` | Continuation of the first-principles RAG walkthrough with deeper retrieval experiments |
| `RAG_Comparison_and_Context_Engineering.ipynb` | Advanced topics: cross-encoder reranking, multi-query retrieval vs. HyDE, PageIndex on your own PDF, vector RAG vs. PageIndex shootout, and context engineering (chunk sizes, retrieval count, ordering) |

## Topics covered

- **Document loading & chunking** — splitting research papers into retrievable passages
- **Naive RAG** — build a basic retrieve-and-generate pipeline, then break it with failing queries
- **Hybrid search** — combining semantic (vector) search with BM25 keyword search
- **Contextual retrieval** — Anthropic's technique for improving cross-document questions
- **Reranking** — precision upgrade using cross-encoders (e.g. `cross-encoder/ms-marco-MiniLM-L-6-v2`)
- **Multi-query retrieval** — generating question variations and comparing with HyDE
- **PageIndex** — building a tree index over your own uploaded PDF
- **Context engineering** — experimenting with chunk size, number of retrieved chunks, and ordering
- **Vector RAG vs. PageIndex** — side-by-side shootout scored manually

## Setup

The notebooks are designed to run in **Google Colab** (they use `!pip` installs and Colab-specific outputs), but they can also run locally in Jupyter.

Install the core dependencies:

```bash
pip install openai chromadb rank_bm25 sentence-transformers pypdf tiktoken anthropic
```

Additional packages used across the notebooks:

```bash
pip install google-genai transformers torch
```

### API keys

Several notebooks call **Google Gemini** via the `google.genai` client:

```python
client = genai.Client(api_key="GEMINI_API_KEY")
```

Set your API key as an environment variable or pass it directly in the notebook cell before running generation steps. Do **not** commit real API keys to version control.

## How to run

1. Open a notebook in Google Colab or Jupyter:
   ```bash
   jupyter notebook RAG_Basics-1.ipynb
   ```
2. Run the **Setup** cell to install dependencies.
3. Set your `GEMINI_API_KEY` when prompted by the notebook.
4. Run the cells top to bottom. Each section is independent and builds on the previous ones.

## Repository structure

```
RAG_Basics_And_Advanced/
├── README.md
├── RAG_Basics-1.ipynb
├── RAG_Basics-2.ipynb
├── RAG_Comparison_and_Context_Engineering.ipynb
└── .ipynb_checkpoints/
```

## Notes

- The research documents used in the notebooks are curated summaries (not verbatim copies) of papers such as the original RAG paper (Lewis et al., 2020), DPR, HyDE, Self-RAG, GraphRAG, CRAG, RAFT, and related retrieval/language-model work. Source links point to the original arXiv papers.
- Distractor documents are included deliberately so you can observe how a RAG system handles irrelevant context.
- Some cells write helper files (e.g. `research_rag_documents.py`) to your working directory at runtime.

## License

This repository is for educational purposes. No code changes or pushes are made as part of this README.
