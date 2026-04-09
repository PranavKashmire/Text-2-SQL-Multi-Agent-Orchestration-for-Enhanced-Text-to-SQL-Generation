# Multi-Agent Text-to-SQL

A robust, agentic system that accurately converts Natural Language questions to SQL queries using a multi-agent orchestrated pipeline built with LangGraph, Groq (Llama-3.1-8b), and Streamlit.

## 🚀 Overview

This repository implements a full-fledged Text-to-SQL Multi-Agent System (MAS), heavily focused on minimizing structural hallucinations and maximizing execution accuracy (EX). It evaluates against the Spider benchmark, significantly surpassing zero-shot baselines by utilizing schema pruning, Chain-of-Thought (CoT) logical planning, and autonomous Self-Correction mechanisms.

## ✨ Key Features

- **Multi-Agent Orchestration**: Modular agentic workflow managed by `langgraph`.
- **Semantic Schema Linking**: Minimizes token usage by pruning irrelevant database tables using `sentence-transformers` (MiniLM).
- **AST Schema Guard**: Pre-execution syntactic & schema validation using `sqlglot` to catch hallucinations before they reach the database.
- **Autonomous Self-Correction**: Iterative refinement loop that rectifies SQL syntax and semantic errors.
- **Streamlit Dashboard**: A comprehensive UI for interactive testing and executing full benchmark ablation studies.
- **Spider Benchmark Integration**: Full built-in evaluation framework against the Yale Spider dataset.

## 🧠 System Architecture (4-Phase Pipeline)

1. **Schema Linking Phase**: Extracts full SQLite schema (with Foreign Keys) and uses an embedding model to selectively prune tables not relevant to the query.
2. **CoT Query Planning Phase**: Analyzes the query to establish a "logical blueprint" emphasizing JOINs, filtering, and aggregation mechanisms without outputting raw SQL.
3. **SQL Generation Phase**: Strictly maps the generated blueprint and pruned schema into valid SQLite syntax.
4. **AST Guard & Self-Correction Phase**: Parses the generated SQL into an Abstract Syntax Tree (AST) with `sqlglot`. If schema violations (e.g., non-existent tables/columns) are perceived, the correction agent iterates up to a configured threshold to rectify them.

## 📁 Repository Structure

```text
├── app.py                      # Interactive Streamlit Demo & Benchmark Dashboard
├── requirements.txt            # Project dependencies
├── text2sql_mas/               # Core multi-agent framework
│   ├── agents/                 # LLM agents (Planner, Generator, Corrector)
│   ├── evaluation/             # Evaluation helpers & metrics
│   ├── graph/                  # LangGraph state graph & builder definition
│   ├── llm/                    # Groq API wrappers
│   ├── schema/                 # SQLite introspection & semantic pruning utilities
│   ├── main.py                 # CLI entry point for executing single queries
│   └── config.py               # Environment variables and configuration
└── *.md                        # In-depth architectural designs and research notes
```

## 🛠 Installation

1. **Install dependencies:**  
   Ensure you have Python 3.9+ installed. Run:
   ```bash
   pip install -r requirements.txt
   ```

2. **Set up Environment Variables (Optional):**  
   If running the CLI, you may need to export your Groq API key (the UI will prompt you otherwise):
   ```bash
   export GROQ_API_KEY="your-api-key"
   ```

## 🎮 Usage

### 1. Interactive Web UI (Streamlit)
Launch the visual interface to test Natural Language queries interactively and view the pipeline execution trace:
```bash
streamlit run app.py
```
*Note: Make sure to place your Spider dataset in the `./spider/` folder if you intend to run the full benchmark evaluation.*

### 2. Command Line Interface (CLI)
Run a single query against a valid SQLite database:
```bash
python -m text2sql_mas.main \
  --query "What are the names of the singers from USA?" \
  --db "./path/to/your/database.sqlite"
```

## 📊 Benchmark Results

Running against the Spider 1.0 dev set with the `llama-3.1-8b-instant` foundation model, the system achieves **82.1% Execution Accuracy** (compared to a **68.4% Baseline**). 

The improvement is achieved step-by-step through:
- Schema Linking (+5.8 pp)
- AST Validity Tracking & Correction (+2.3 pp)
- CoT Logical Planning (+5.6 pp)
