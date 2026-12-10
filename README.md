# ☕ Coffee Barista Assistant — Hybrid RAG with Google Gemini

> An intelligent conversational assistant powered by **Google Gemini**, built and demonstrated during the **"BUILD WITH GOOGLE: RAG & Gemini"** hands-on developer workshop.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-GenAI%20SDK-4285F4?style=flat-square&logo=google&logoColor=white)
![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-FF6F00?style=flat-square)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

---

## 📌 Problem & Overview

When customers order, their requests are often subjective and constraint-heavy at the same time:
> *"I have $5, want something cold with a cinnamon kick to wake me up, but I am lactose intolerant."*

Traditional systems fail on this dual requirement:
- **Keyword / Relational Search** cannot parse subjective sensory notes like *"refreshing with a kick"*.
- **Pure Vector Search (Standard RAG)** understands the vibe, but ignores hard mathematical ceilings or allergen exclusions because similarity scores don't enforce strict boolean safety.

This project implements a **Hybrid Retrieval-Augmented Generation (RAG)** pipeline:
1. **Semantic Search (ChromaDB + Gemini Embeddings):** Retrieves items matching sensory descriptions, mood, and flavor profiles.
2. **Relational Search (SQLite):** Strictly enforces hard constraints (max budget, stock availability, allergen safety).
3. **Agent Orchestration (Google Gemini):** Extracts entities from natural language, calls the hybrid search tool dynamically, and responds conversationally without hallucinations.

---

## 🏗️ Architecture

```text
User Request (Natural Language)
            │
            ▼
┌─────────────────────────┐
│      Google Gemini      │ ──► Extracts price cap, allergens, and flavor notes
└───────────┬─────────────┘
            │ Tool Call: hybrid_menu_search(...)
            ▼
┌─────────────────────────┐
│   Hybrid Search Engine  │
├─────────────────────────┤
│ 1. ChromaDB (Vector)    │ ──► Matches flavor / vibe via embeddings
│ 2. SQLite (Relational)  │ ──► Filters WHERE price <= X AND allergens NOT IN (...)
└───────────┬─────────────┘
            │ Grounded Menu Results
            ▼
┌─────────────────────────┐
│     Gemini Response     │ ──► Accurate, grounded, conversational recommendation
└─────────────────────────┘
```

---

## 📁 Project Structure

```text
coffeebaristaworkshop/
├── app.py                              # Streamlit chat UI & auto-seeding entrypoint
├── requirements.txt                    # Python dependencies
└── coffebaristaagent/
    ├── agent.py                        # Gemini chat setup, fallback models, tool wiring
    ├── retriever.py                    # Hybrid ChromaDB + SQLite retrieval pipeline
    ├── init_hybrid_db.py               # Builds SQLite & ChromaDB embeddings from menu.json
    └── menu.json                       # Ground-truth menu items, prices, tags, allergens
```

---

## 🚀 Setup & Run Locally

1. **Clone & create a virtual environment:**
   ```bash
   git clone https://github.com/jumakitula/coffeebaristaworkshop.git
   cd coffeebaristaworkshop
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Configure environment variables:**
   Create a `.env` file in the repository root:
   ```env
   GEMINI_API_KEY=your_google_gemini_api_key
   ```

3. **Run the Streamlit app:**
   ```bash
   streamlit run app.py
   ```
   *(On first run, `app.py` automatically seeds the local SQLite database and ChromaDB vector store from `coffebaristaagent/menu.json`.)*
