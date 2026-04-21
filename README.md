# RAG System — Italian Supercars

**Deep Learning — BSc Data Science for Responsible Business — Centrale Lyon 2025-2026**  
**Maximilien Degueldre**

---

## Overview

Retrieval-Augmented Generation (RAG) pipeline built on 8 Wikipedia pages about Italian supercar manufacturers. The system retrieves relevant passages from a vector database and generates answers using a Hugging Face LLM.

## Knowledge Base

8 Wikipedia pages: Ferrari, Lamborghini, Maserati, Pagani Automobili, Enzo Ferrari, Ferruccio Lamborghini, Ferrari F40, Lamborghini Miura.

## Stack

Component = Tool 

Text splitting = `langchain` RecursiveCharacterTextSplitter 
Embeddings = `sentence-transformers` (MiniLM, MPNet) 
Vector database = `ChromaDB` 
LLM = Hugging Face (TinyLlama, GPT-2) 
Interface = `Gradio` 

## Project Structure

```
RAG_Supercars.ipynb   # main notebook
```

The ChromaDB database is created automatically when running the notebook.

## How to Run

1. Open `RAG_Supercars.ipynb`
2. Run all cells from top to bottom
3. The Gradio interface launches at the end

## Sections

0. Install dependencies
1. Data Preparation — scrape Wikipedia pages
2. Embedding Generation — encode chunks with SentenceTransformer
3. Vector Database Setup — index embeddings in ChromaDB
4. Integration with Hugging Face LLM — load TinyLlama
5. System Implementation — end-to-end RAG pipeline
6. Evaluation and Optimization — Hit@5, MRR, prompt comparison, top-k analysis, LLM comparison
7. Gradio Interface — user-friendly Q&A interface
