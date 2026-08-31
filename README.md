# Learning Memory in LLMs (LangGraph)

This repository contains a comprehensive guide and implementation examples for managing memory in Large Language Models (LLMs) using LangGraph. The project is divided into workflows focusing on both Short-Term Memory (STM) and Long-Term Memory (LTM).

It is structured as a series of Jupyter Notebooks that you can follow along as step-by-step tutorials, ranging from basic memory persistence to advanced Postgres-backed Long-Term Memory storage.

## 💡 Why Memory Management Matters?
- **Cost Reduction**: Summarizing or trimming short-term memory ensures you don't overpay for massive context windows on every API call.
- **Improved UX**: Long-term memory allows your chatbot to learn user preferences (e.g., "I teach AI on YouTube") and personalize responses without users repeating themselves.
- **Performance**: Prevents LLMs from hallucinating or losing focus by keeping the most relevant context fresh and filtering out noise.

## 🗂️ Workflows and Notebooks

### Short-Term Memory (STM)
*Short-Term Memory handles the immediate context window of a conversation. These notebooks demonstrate how to effectively manage, persist, trim, and summarize this context to keep the model responsive without hitting token limits.*

- **[1_stm.ipynb](./1_stm.ipynb)**: Introduction to Short-Term Memory. Explains how to pass basic message history (state) to an LLM.
- **[2_stm_persistence.ipynb](./2_stm_persistence.ipynb)**: Adding persistence to STM to retain context across different turns in a single session.
- **[3_stm_trimming.ipynb](./3_stm_trimming.ipynb)**: Strategies for trimming older messages when the conversation exceeds token limits.
- **[4_stm_deletion.ipynb](./4_stm_deletion.ipynb)**: Explicitly deleting older or specific messages from the conversation state to free up memory.
- **[5_stm_summarization.ipynb](./5_stm_summarization.ipynb)**: Implementing a summarization node to condense old messages into a rolling summary, keeping context while drastically reducing token usage.

### Long-Term Memory (LTM)
*Long-Term Memory allows the chatbot to learn and remember user-specific details, preferences, and facts across multiple isolated sessions over time.*

- **[6_ltm_basics.ipynb](./6_ltm_basics.ipynb)**: Introduction to LTM. Covers creating memories, retrieving specific memories, retrieving all memories, and using semantic search to find relevant context.
- **[7_ltm_implementation.ipynb](./7_ltm_implementation.ipynb)**: Building the full LTM graph:
  - Reading existing user memories to personalize responses.
  - Dynamically extracting and creating new memories.
  - Preventing memory duplication (validating if a memory is new).
  - A merged workflow combining both chatting and memory creation.
- **[8_ltm_postgres.ipynb](./8_ltm_postgres.ipynb)**: Productionizing LTM by backing it with a persistent PostgreSQL store (`PostgresStore`) to securely save memories across app restarts.

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- Jupyter Notebook (`pip install notebook`)
- Docker (Optional: needed for Postgres LTM persistence)

### Setup

1. **Clone the repository and install dependencies**:
   Make sure you have LangGraph, LangChain, and other necessary libraries installed.
   ```bash
   pip install langgraph langchain langchain-openai psycopg[binary,pool] langgraph-checkpoint-postgres
   ```

2. **Environment Variables**:
   Create a `.env` file in the root directory and add your API keys (e.g., `OPENAI_API_KEY`).

3. **Running the Postgres Database** (For Notebook 8):
   Use the provided `docker-compose.yml` to spin up a local PostgreSQL instance on port `5442`.
   ```bash
   docker-compose up -d
   ```

4. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```
   Open the notebooks in order from 1 to 8 to follow the full curriculum!

## 🛠️ Architecture Highlights
- **LangGraph StateGraphs**: Used to orchestrate chat nodes, memory extraction nodes, and summarization logic.
- **Structured Output**: Uses LLMs with structured outputs (Pydantic models) to reliably decide *if* a memory should be stored and *what* that memory is.
- **BaseStore & PostgresStore**: LangGraph's abstractions for saving Long-Term Memory documents in Namespaces (e.g., `("user", user_id, "details")`).

### Memory Architecture Flow

```mermaid
graph TD
    %% Short-Term Memory Workflow
    subgraph STM [Short-Term Memory Flow]
        A[User Input] --> B[Chat Node]
        B --> C{Token Count > Limit?}
        C -- Yes --> D[Trim / Summarize Node]
        C -- No --> E[Return Response]
        D --> E
    end

    %% Long-Term Memory Workflow
    subgraph LTM [Long-Term Memory Flow]
        F[User Input] --> G[Memory Decision LLM]
        G --> H{Should Write?}
        H -- Yes --> I{Is Memory New?}
        I -- Yes --> J[Save to PostgresStore]
        I -- No/Duplicate --> K[Ignore / Update]
        H -- No --> L[Continue Conversation]
        J --> L
        L --> M[Read LTM & Inject to System Prompt]
    end
```

## 🔧 Technologies Used
- **[LangGraph](https://langchain-ai.github.io/langgraph/)**: For stateful workflow orchestration and memory stores.
- **[LangChain](https://python.langchain.com/)**: For LLM integrations and structured outputs.
- **[PostgreSQL](https://www.postgresql.org/)**: As a robust backend for persistent, long-term memory via `langgraph-checkpoint-postgres`.
- **[Jupyter](https://jupyter.org/)**: For interactive, step-by-step learning.

## ⚠️ Troubleshooting
- **Postgres Connection Refused**: The `docker-compose.yml` maps Postgres to port **5442** locally (to avoid conflicts with default 5432). Ensure your `DB_URI` explicitly specifies `5442` (as shown in notebook 8).
- **Missing Module Errors**: Ensure you have installed all dependencies, especially `psycopg[binary,pool]` which is required for LangGraph's Postgres checkpointer to function properly.
- **No API Key**: If you see an authentication error, verify that you have created a `.env` file containing `OPENAI_API_KEY=your_key_here`.
