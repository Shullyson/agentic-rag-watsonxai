# Agentic RAG 

This notebook-based project demonstrates how to build an agentic retrieval-augmented generation (RAG) workflow with IBM watsonx.ai LLMs and embeddings. The pipeline loads public website content, chunks the text, stores embeddings in Chroma, and wires the retriever into a LangChain agent that can decide when to call tools while keeping conversation memory.

## Features
- Automated installation of core LangChain, IBM Watsonx, and vector-store dependencies.
- Credential prompts to securely collect the watsonx API key and project ID at runtime.
- Web scraping via `WebBaseLoader`, token-aware chunking, and Chroma vector storage.
- Custom retrieval tool defined in the notebook that fetches context from the vector store.
- JSON-formatted agent loop with conversation memory for multi-turn questioning.

## Prerequisites
- Python 3.9+ environment (virtual environment recommended).
- Access to IBM watsonx.ai with a valid API key and project ID.
- Internet access to reach the public website URLs you plan to ingest.

## Setup
1. **Clone or copy the project files** so that `agentic-rag.ipynb` and this README share the same directory.
2. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. **Launch Jupyter (or VS Code notebooks) and open `agentic-rag.ipynb`.**
4. **Run the first cell** to install the required packages:
   - `langchain`
   - `langchain-ibm`
   - `langchain-community`
   - `ibm-watsonx-ai`
   - `chromadb`
   - `tiktoken`
   - `beautifulsoup4` (installed as `bs4`)
5. **Execute the cells sequentially.** When prompted, provide your watsonx API key and project ID.

## How It Works
- **Initialization:** Configures `WatsonxLLM` and `WatsonxEmbeddings` with deterministic decoding parameters.
- **Data ingestion:** Downloads and splits public web pages to create manageable text chunks.
- **Vector store:** Persists embeddings with Chroma and exposes a retriever interface.
- **Tooling:** Defines a `@tool` function that queries the retriever for supporting context.
- **Agent pipeline:** Constructs a JSON-based prompt, integrates conversation memory, and wraps everything into a LangChain `AgentExecutor` for tool-aware responses.
- **Queries:** Demonstrates single- and multi-question interactions where the agent dynamically decides whether to consult the knowledge base.

## Customization Ideas
- Update the URL list in `agentic-rag.ipynb` to point at any public websites you want indexed, then rerun the ingestion steps.
- Adjust `chunk_size`, `chunk_overlap`, or embedding models to match your domain.
- Introduce additional tools (search APIs, calculators) and register them with the agent.
- Swap decoding parameters (temperature, stop sequences) for different response styles.

## Troubleshooting
- **Installation hangs:** Ensure the notebook kernel has network access; rerun only the affected `%pip` line.
- **Authentication errors:** Double-check the watsonx API key and project ID entries; they are case-sensitive.
- **Vector store collisions:** If rerunning often, delete the local `.chromadb` directory to start fresh.

## Next Steps
- Package the ingestion and agent steps into reusable Python scripts or modules.
- Persist conversation history or analytics for later review.
- Deploy the agent behind an API or chat interface for broader access.
