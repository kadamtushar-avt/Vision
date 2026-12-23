<div align="center">
  <img src="assets/vision_logo.png" alt="Vision logo" width="600">

# LangGraph RAG PDF Chatbot

[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)](https://www.langchain.com/)
</div>

A Streamlit chatbot that lets users upload PDF documents, maintain separate chat threads, and ask questions about indexed documents. The project uses LangGraph for conversation state and LangChain integrations for retrieval and tools.

## Features

- Upload and index PDFs through the Streamlit sidebar
- Chat with document content using a thread-specific context
- Reopen and switch between past conversation threads
- Persistent thread state and document metadata
- Streaming assistant responses and tool status updates

## Project Files

- `streamlit_rag_frontend.py` - Streamlit user interface
- `langgraph_rag_backend.py` - LangGraph chatbot backend
- `requirements.txt` - Python dependencies

## Requirements

- Python 3.10 or newer
- API credentials for the model/provider configured by the backend

## Setup

1. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

3. Create a `.env` file for credentials required by the backend, for example:

   ```env
   GROQ_API_KEY=your_api_key
   GOOGLE_API_KEY=your_api_key
   OPENAI_API_KEY=your_api_key
   ```

   Only add keys for the providers your backend uses.

## Run

Start the Streamlit application from the project directory:

```powershell
streamlit run streamlit_rag_frontend.py
```

Open the local URL shown by Streamlit, upload a PDF, and start chatting.

## Notes

- The chatbot stores conversation threads and application data locally.
- Keep API keys in `.env`; do not commit credential files or indexed private documents.
- Add provider-specific environment variables if the backend is configured for additional model or search services.
