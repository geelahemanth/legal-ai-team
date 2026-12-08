# ⚖️ Legal AI Team
### Multi-Agent AI System for Legal Document Analysis

Legal AI Team is an AI-powered application that uses multiple specialized AI agents to analyze legal documents, review contracts, identify potential risks, and perform legal research.

Instead of relying on a single AI model, the system uses **LangGraph** to coordinate specialized agents that collaborate to produce a consolidated analysis.

## 🚀 Key Features

- 📄 **Contract Review** – Analyze legal documents and identify important clauses.
- 🔍 **Legal Research** – Retrieve external legal information when needed.
- ⚠️ **Risk Assessment** – Identify potential contractual risks.
- 🛡️ **Compliance Checks** – Review documents against relevant requirements.
- 🤖 **Multi-Agent Collaboration** – Coordinate specialized AI agents to solve different tasks.
- 📚 **RAG** – Retrieve relevant information from uploaded legal documents.

## 🧠 AI Agents

| Agent | Responsibility |
|---|---|
| Researcher / Legal Advisor | Performs external legal research. |
| Contract Analyst | Analyzes contracts and identifies risks. |
| Legal Strategist | Evaluates findings and provides recommendations. |
| Team Lead | Coordinates agents and generates the final response. |

## 🛠️ Tech Stack

- **Language:** Python
- **Agent Orchestration:** LangGraph
- **LLM:** OpenAI
- **Embeddings:** OpenAI Embeddings
- **Vector Database:** ChromaDB
- **Document Processing:** PyPDF
- **External Search:** DuckDuckGo
- **Validation:** Pydantic

## 📚 RAG Pipeline

1. Load and extract text from PDF documents.
2. Split documents into overlapping chunks.
3. Generate embeddings using OpenAI.
4. Store embeddings in ChromaDB.
5. Retrieve relevant content based on user queries.
6. Pass retrieved context to AI agents for analysis.

## 🔐 Security

The project explores input validation, structured output validation, prompt injection protection, untrusted document handling, and safer tool execution.

## 🚧 Future Improvements

- Hybrid Search (Dense + BM25)
- Reciprocal Rank Fusion (RRF)
- Cross-Encoder Reranking
- RAG and Agent Evaluation
- Improved Guardrails and Observability

## ⚖️ Disclaimer

This project is for educational and research purposes only. It does not replace professional legal advice. AI-generated results should always be verified.

---

<p align="center">
  <strong>Exploring the engineering behind collaborative AI systems.</strong>
</p>
