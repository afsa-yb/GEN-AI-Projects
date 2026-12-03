# GEN-AI-Projects

A collection of practical **Generative AI** tools and intelligent agents built to explore real-world applications of Large Language Models, Retrieval-Augmented Generation (RAG), and AI-powered automation.

Each project lives in its own folder with its own README, so you can explore its architecture, implementation, and setup independently.

Built with **Python, LangChain, Streamlit, tree-sitter, ChromaDB, embeddings** and open or free-tier language models (Llama, Qwen and others).

---

## Projects

| Project | What it does | Main tech |
|---|---|---|
| [**codebase-agent**](./codebase-agent) | Ask questions about any code repository in plain English and get answers with file and line citations. Also generates PR descriptions from a git diff. | Python, tree-sitter, ChromaDB, LLM tool-calling |
| [**ResearchGPT**](./ResearchGPT) | Chat with research papers and documents: ask questions and get answers grounded in the document's content using RAG. | Python, embeddings, RAG, LLM |

---

## codebase-agent

**The problem:** Joining a large codebase is slow. You need to find where things happen, understand how components connect, and identify what might break when you make changes.

**What it does:**
- **`index`** reads a project and splits it into functions, methods and classes using a code parser, ensuring no function is cut in half.
- **`ask`** answers questions like *"where is login handled?"* or *"what breaks if I change `url_for`?*" and cites exact files and lines.
- **`describe-pr`** reads your `git diff` and generates a PR description with a risk section.

**How the agent works:** The AI model has three tools (search code by meaning, read a function in full, and find what uses a name) and can use them several times in a row before answering. This iterative tool-calling loop makes it an agent rather than a simple search system.

**Tested on:** A real open-source project (Flask, approximately 1,000 code chunks).

---

## ResearchGPT

**The problem:** Reading and extracting useful information from lengthy research papers and documents can be time-consuming. Finding relevant information and getting answers grounded in the original text is challenging.

**What it does:**
- Ingests research papers and documents.
- Converts document content into embeddings.
- Retrieves relevant passages based on user questions.
- Generates context-aware answers grounded in retrieved document content.
- Supports conversational interaction with uploaded documents.

**How it works:** ResearchGPT combines document processing, vector-based retrieval and Large Language Models through a Retrieval-Augmented Generation (RAG) pipeline to provide answers based on the source material.

---

## License

Released under the [MIT License](./LICENSE).

---

## Author

**Afsa Bhas**

[GitHub Profile](https://github.com/afsa-yb)
 
