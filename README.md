# PDF Question-Answering Chatbot (RAG)

A small Retrieval-Augmented Generation project that answers questions from a PDF.

## How it works
1. Reads the PDF with pypdf and splits the text into overlapping chunks
2. Converts chunks to embeddings using sentence-transformers (all-MiniLM-L6-v2)
3. Finds the 3 chunks most similar to the question using cosine similarity
4. Sends those chunks and the question to the Gemini API, with instructions to answer only from the context

## Tech
Python, pypdf, sentence-transformers, NumPy, Google Gemini API, Google Colab

## Limitations
- Fixed-size chunking can cut sentences in the middle
- Works best on small, text-based PDFs
- No web interface

## Future improvements
- Sentence-aware chunking
- A vector database such as FAISS or Chroma
- A simple Streamlit interface
