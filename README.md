# GenAI & Agentic AI – 60‑Day Learning Template

This repo is a **starter template** for your 60‑day journey into **Generative AI**, **RAG**, and **Agentic AI**, designed for a **Solution Engineering / Security / DevOps** background.

It’s organized into three main areas:

- `notebooks/` – hands‑on experiments for prompting, RAG, and agents.
- `src/` – reusable library‑style code to turn experiments into mini‑apps.
- `examples/` – sample data and simple CLI / API entrypoints.

## Getting Started

1. **Clone this repo** (once you upload it to GitHub):

   ```bash
   git clone <your-github-url>.git
   cd genai-agentic-ai-60day-template
   ```

2. **Create and activate a virtual env (optional but recommended):**

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure API keys:**

   - Copy `.env.example` → `.env`
   - Fill in your keys:

   ```env
   OPENAI_API_KEY=sk-...
   OPENAI_BASE_URL=https://api.openai.com/v1
   ```

5. **Open the notebooks:**

   ```bash
   jupyter lab   # or: jupyter notebook / VS Code notebooks
   ```

   Start with:

   - `notebooks/01_prompting_basics.ipynb`
   - `notebooks/02_rag_over_docs.ipynb`
   - `notebooks/03_agents_and_tools.ipynb`

## Repo Structure

```text
genai-agentic-ai-60day-template/
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ .env.example
├─ notebooks/
│  ├─ 01_prompting_basics.ipynb
│  ├─ 02_rag_over_docs.ipynb
│  └─ 03_agents_and_tools.ipynb
├─ src/
│  ├─ __init__.py
│  ├─ config.py              # loads env / API keys
│  ├─ llm_utils.py           # wrapper helpers for LLM calls
│  ├─ rag/
│  │  ├─ __init__.py
│  │  └─ simple_rag_pipeline.py
│  └─ agents/
│     ├─ __init__.py
│     └─ simple_tool_agent.py
└─ examples/
   ├─ data/
   │  └─ sample_docs/
   │     ├─ hashicorp_notes.txt
   │     └─ terraform_errors.txt
   └─ cli/
      ├─ rag_chat_cli.py
      └─ agent_cli.py
```

## Suggested Use Along the 60‑Day Plan

Rough mapping:

- **Days 1–10 (Foundations & Prompting)**  
  - Work primarily in `notebooks/01_prompting_basics.ipynb`
  - Optionally add helper functions in `src/llm_utils.py`.

- **Days 11–25 (RAG & Vector Search)**  
  - Build out `notebooks/02_rag_over_docs.ipynb`
  - Implement / extend `src/rag/simple_rag_pipeline.py`
  - Use `examples/data/sample_docs/` as your first corpus.

- **Days 26–45 (Agents & Tools)**  
  - Work in `notebooks/03_agents_and_tools.ipynb`
  - Implement `src/agents/simple_tool_agent.py`
  - Try `examples/cli/agent_cli.py` as a starting point.

- **Days 46–60 (Capstone)**  
  - Create new notebooks (e.g. `04_capstone_<project>.ipynb`)
  - Turn them into mini‑apps via `examples/cli/` or a simple FastAPI app.

## Next Steps / Ideas

- Add an HTTP API (FastAPI) that exposes:
  - `/rag/chat`
  - `/agent/plan`
- Plug in a real vector DB (Weaviate, Milvus, pgvector) instead of in‑memory.
- Connect to your **real SE docs**:
  - Terraform/Vault product docs
  - Internal solution briefs
  - Customer notes (sanitized)

Enjoy hacking on this and evolving it as your personal GenAI/Agentic playground. 🚀