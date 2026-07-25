# Email Drafting Agent

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/Framework-CrewAI-FF6B35?style=flat-square&logoColor=white)
![OpenAI](https://img.shields.io/badge/LLM-GPT--4o--mini-412991?style=flat-square&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A CrewAI two-agent system that drafts professional emails. An analyst agent extracts requirements, then a writer agent produces the final email.

**Author:** Zaid Alam — Senior Full Stack Developer & GenAI/ML Engineer

---

## Tech Stack

| Component      | Technology       |
|-----------------|-------------------|
| Framework       | CrewAI            |
| LLM             | GPT-4o-mini       |

---

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env
```

---

## Usage

```bash
# Default example
python agent.py

# Custom email
python agent.py \
  --context "Apologize for the delayed delivery of the software project" \
  --tone "apologetic but confident" \
  --recipient "the client project manager"
```

---

## Architecture

```
Context → [Analyst Agent] → Email Brief → [Writer Agent] → Final Email
```

---

## About the Author

**Zaid Alam**  
Senior Full Stack Developer & GenAI/ML Engineer  
Building production-grade agentic AI systems using LangGraph, RAG pipelines, and MCP-based tool orchestration.