# 🎬 Movie RAG Chatbot

A **Retrieval-Augmented Generation (RAG)** chatbot that answers questions about movies using the [Wikipedia Movie Plots](https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots) dataset from Kaggle.

Ask it anything — plot summaries, themes, character arcs — and it retrieves the most relevant movie chunks and generates a grounded answer.

---

## 🏗️ Architecture

```
User Question
     │
     ▼
 HuggingFace Embeddings          ← sentence-transformers/all-MiniLM-L6-v2
 (encode the question)
     │
     ▼
 FAISS Vector Search             ← finds top-3 most relevant movie chunks
     │
     ▼
 Prompt Assembly                 ← question + retrieved context
     │
     ▼
 HuggingFace LLM                ← google/flan-t5-large (free inference API)
     │
     ▼
 Answer + Source chunks shown in UI
```

## 🗂️ Project Structure

```
rag-chatbot/
├── app.py              # Streamlit UI
├── ingest.py           # Load CSV → chunk → embed → save FAISS index
├── rag_pipeline.py     # Load index + LLM → RetrievalQA chain
├── requirements.txt
├── README.md
└── data/
    └── wiki_movie_plots_deduped.csv   ← download from Kaggle
```

## 🚀 Quick Start

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/rag-chatbot.git
cd rag-chatbot
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the dataset
Go to [Kaggle: Wikipedia Movie Plots](https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots), download `wiki_movie_plots_deduped.csv`, and place it inside the `data/` folder.

### 4. Get a free HuggingFace token
Sign up at [huggingface.co](https://huggingface.co) → Settings → Access Tokens → New token (read-only is fine).

### 5. Build the FAISS index
```bash
python ingest.py
```
This runs once, takes ~90 seconds, and saves the index locally.

### 6. Launch the app
```bash
streamlit run app.py
```

Open http://localhost:8501 in your browser. Enter your HF token in the sidebar and click **Load Chain**.

---

## 💬 Example Questions
- *"What happens in Inception?"*
- *"Tell me about a movie involving a heist."*
- *"Which films are set during World War II?"*
- *"What is the plot of The Godfather?"*

## 🛠️ Tech Stack

| Component | Library |
|-----------|---------|
| Orchestration | LangChain |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (local) |
| Vector Store | FAISS |
| LLM | `google/flan-t5-large` via HuggingFace Inference API |
| UI | Streamlit |
| Dataset | Wikipedia Movie Plots (Kaggle) |

## 📈 Possible Improvements
- Swap `flan-t5-large` for a larger model (Mistral, Llama 3) for better answers
- Add metadata filtering (genre, year, director)
- Deploy to Streamlit Cloud or Hugging Face Spaces
- Add conversational memory with `ConversationalRetrievalChain`
