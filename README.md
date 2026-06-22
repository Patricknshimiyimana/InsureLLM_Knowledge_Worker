# 🏢 InsureLLM Knowledge Worker

A RAG-powered AI assistant and evaluation dashboard for the fictional insurance company **Insurellm**.

---

## Setup

### 1. Clone & enter the project directory
```bash
cd "InsureLLM - Knowledge Worker"
```

### 2. Create a `.env` file with your API key
```env
GROQ_API_KEY=your-groq-key-here
```

### 3. Install dependencies

**Option A — pip (recommended for most users)**
```bash
pip install -r requirements.txt
```

**Option B — uv**
```bash
pip install uv          # install uv once
uv pip install -r requirements.txt
```

---

## Running

### Chat Assistant
```bash
python app.py
```
Opens a Gradio UI at `http://localhost:7860` where you can ask questions about Insurellm.

### Evaluation Dashboard
```bash
python evaluator.py
```
Opens a Gradio dashboard to benchmark retrieval (MRR, nDCG, keyword coverage) and answer quality (accuracy, completeness, relevance) using LLM-as-a-judge.

---

## First-time ingestion

Before running the app for the first time, you must build the vector store:
```bash
python pro_implementation/ingest.py
```
This loads all markdown files from `knowledge-base/`, splits and enriches them with LLM-generated headlines + summaries, embeds them with OpenAI, and stores them in `preprocessed_db/`.

---

## Project Structure

```
├── app.py                  # Chat UI entry point
├── evaluator.py            # Evaluation dashboard entry point
├── requirements.txt        # Python dependencies
├── knowledge-base/         # Source documents (markdown)
│   ├── company/            # About, careers, culture, overview
│   ├── products/           # 8 AI insurance products
│   ├── contracts/          # 32 client contracts
│   └── employees/          # 32 employee profiles
├── pro_implementation/     # Advanced RAG pipeline
│   ├── ingest.py           # LLM-powered chunking + embedding
│   └── answer.py           # Query rewriting, dual retrieval, re-ranking
└── evaluation/             # Evaluation framework
    ├── eval.py             # MRR, nDCG, LLM-as-a-judge logic
    ├── test.py             # TestQuestion model
    └── tests.jsonl         # Test dataset with reference answers
```
