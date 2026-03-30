# RAG Pipeline with LangChain + ChromaDB

## What is RAG?
Retrieval Augmented Generation — combines document retrieval 
with LLM generation to answer questions about custom documents.

## Pipeline
1. Store — split docs into chunks, convert to embeddings, store in ChromaDB
2. Retrieve — embed query, find similar chunks via similarity search
3. Generate — send retrieved context + question to LLM

## Tech Stack
Python, LangChain, ChromaDB, HuggingFace Sentence Transformers

## How to Run
pip install langchain langchain-community chromadb sentence-transformers
jupyter notebook rag_langchain.ipynb
