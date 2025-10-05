#  RAG Assistant — Transformer Paper QA Bot

This project is a **Retrieval-Augmented Generation (RAG)** assistant built using **LangChain**, **Hugging Face**, and **Chroma** vector store.  
It answers questions directly from custom documents — in this case, the *Attention Is All You Need* paper (Transformer architecture).

---

##  Features
- Document ingestion from PDFs
- Text chunking with LangChain
- Vector embeddings with MiniLM
- Context-based QA with Flan-T5 model
- Interactive chat loop inside Jupyter Notebook

---

##  Tech Stack
| Component | Tool/Library |
|------------|--------------|
| Document Loader | PyMuPDFLoader |
| Vector Store | Chroma |
| Embeddings | Sentence Transformers (`paraphrase-MiniLM-L3-v2`) |
| LLM | `google/flan-t5-base` |
| Framework | LangChain |
| Environment | Jupyter Notebook |

---

##  Example Queries
Try asking:
- “What is self-attention?”
- “What is multi-head attention?”
- “Why did the authors remove recurrence?”
- “What datasets were used for training?”

---

## Setup Instructions

1. Clone this repo  
2. Install dependencies:
   ```bash
   pip install langchain chromadb sentence-transformers pymupdf tqdm

3. Place your PDFs in the docs/ folder
4. Run the notebook rag_assistant.ipynb cell by cell
   eg: Question: What is self attention?
    Answer: The self-attention mechanism allows each word to attend to all other words in the same sentence, computing weighted averages based on learned   attention scores.


Author

Diya Panda
B.Tech CSE @ KIIT University
Agentic AI Developer Certification — Module 1 Project
