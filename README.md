# News Research Tool 📈📰

An end-to-end *Retrieval-Augmented Generation (RAG)* web application built with *Streamlit, **LangChain, **FAISS, **Hugging Face Embeddings, and the **Google GenAI SDK (google-genai)*. It lets you paste up to three news article URLs, indexes their content locally, and answers questions with source citations.

## ✨ Features

- *Multi-URL Ingestion:* Scrapes up to 3 news articles simultaneously using LangChain's WebBaseLoader.
- *Smart Text Chunking:* Splits articles into overlapping chunks (chunk_size=1000, chunk_overlap=200) via RecursiveCharacterTextSplitter to preserve context.
- *Semantic Search with FAISS:* Generates dense embeddings using sentence-transformers/all-MiniLM-L6-v2 and stores them in a local FAISS vector index.
- *Gemini LLM Integration:* Uses the native google-genai client with automatic retry/backoff and model fallback (gemini-2.5-flash → gemini-2.0-flash → gemini-1.5-flash) to handle temporary traffic spikes gracefully.
- *Source Citations:* Displays the exact source URLs retrieved for each answer.

## 🛠️ Tech Stack

- *Frontend / Deployment:* Streamlit & Streamlit Cloud
- *LLM SDK:* google-genai
- *RAG Framework:* LangChain (langchain, langchain-community, langchain-core, langchain-text-splitters)
- *Embeddings:* Hugging Face sentence-transformers/all-MiniLM-L6-v2 (torch, torchvision)
- *Vector Store:* FAISS (faiss-cpu)
- *Web Scraping:* beautifulsoup4

## 📂 Project Structure

```text
news-research-tool/
├── app.py                  # Main Streamlit application & RAG pipeline
├── requirements.txt        # Python dependencies
└── .streamlit/
    └── secrets.toml        # API key configuration (do NOT commit to GitHub)
