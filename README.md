# AI-Powered PDF Chatbot using RAG

A beginner-friendly project to build a question-answering assistant that can answer questions about information contained in PDF documents using Retrieval-Augmented Generation (RAG).

> **Project status: In progress.** This repository is a starter scaffold. Features should only be described as completed after they have been implemented and tested.

## Project Goal

The goal is to let a user provide a PDF document, ask a question in natural language, retrieve relevant text from the document, and generate an answer grounded in the retrieved content.

## Planned Workflow

1. Load and extract text from a PDF.
2. Split the extracted text into smaller chunks.
3. Convert chunks into vector embeddings.
4. Store embeddings in a vector index such as FAISS.
5. Retrieve the most relevant chunks for a user question.
6. Pass the retrieved context and question to a language model.
7. Display the answer and, where possible, the source passages.

## Planned Technology Stack

- Python
- Jupyter Notebook
- LangChain (or a lightweight retrieval implementation)
- Hugging Face embeddings
- FAISS
- A supported large language model API
- Streamlit (for a later user interface)

## Repository Structure

```text
AI-Powered-PDF-Chatbot-RAG/
├── notebooks/
│   └── rag_chatbot.ipynb
├── sample_docs/
│   └── README.md
├── screenshots/
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

Files such as `app.py` and `rag_chatbot.ipynb` will be added as the implementation progresses.

## Setup

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Security Notes

- Never commit API keys, passwords, access tokens, or `.env` files.
- Do not upload private, confidential, or copyrighted PDFs unless you have permission.
- Use `sample_docs/` only for documents that are safe to share publicly.

## Current Progress

- [x] Repository starter structure and project plan
- [ ] PDF text extraction
- [ ] Text chunking
- [ ] Embeddings and vector search
- [ ] Retrieval and LLM answer generation
- [ ] Evaluation with sample questions
- [ ] Streamlit interface
- [ ] Screenshots and usage demonstration

## Author

**Subhan Khan**  
GitHub: [@subhan-ai-ml](https://github.com/subhan-ai-ml)  
LinkedIn: [Subhan Khan](https://www.linkedin.com/in/mr-subhan-027a42217/)

