# 🎬 RAG\_Model – Blade Runner 2049 Script QA System

This project implements a **Retrieval-Augmented Generation (RAG) pipeline** using open-source Large Language Models to answer queries based on the script of the movie *Blade Runner 2049*.

The system efficiently indexes the script, retrieves relevant context, and generates low-latency, high-quality responses.

---

## 🚀 Features

* **RAG Pipeline**: Retrieval + Generation for context-aware answers.
* **LlamaCPP Integration**: Runs open-source *Mistral-7B* locally.
* **Vector Store Indexing**: Built using **LlamaIndex + FAISS** for efficient search.
* **Sentence Embeddings & Reranking**: Improves precision of retrieved results.
* **Real-time Querying**: Streamlit-based interactive interface.
* **GPU Acceleration**: Optimized inference using CUDA.

---

## 🛠️ Tech Stack

* **Python 3.12**
* **LlamaCPP (Mistral-7B-Instruct)**
* **LlamaIndex**
* **Sentence Transformers**
* **PyTorch**
* **Streamlit**
* **FAISS**
* **Redis, Celery, MySQL** (for microservices scalability – optional)

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/its-abhijeet/RAG.git
cd RAG
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Additional dependencies (if not in `requirements.txt`):

```bash
pip install torch transformers sentence-transformers llama-index llama-cpp-python
```

---

## ▶️ Usage

### **1. Index the Data**

```python
from llama_index.core import SimpleDirectoryReader
documents = SimpleDirectoryReader(input_files=["/path/to/BladeRunner2049.pdf"]).load_data()
```

### **2. Build Vector Index**

```python
vector_index = get_build_index(documents, llm)
```

### **3. Query the Script**

```python
response = query_engine.query("What is the role of Deckard?")
print(response)
```

### **4. Run Streamlit App**

```bash
streamlit run app.py
```

---

## 📊 Example Queries

* What is the main theme of the movie?
* Who are the primary characters?
* How many male and female characters are in the movie?
* Does the script pass the Bechdel test?
* What is the role of Deckard?

---

## 📐 System Design

* **Input**: Movie script PDF.
* **Indexing**: Sentence-level embedding + FAISS storage.
* **Query Processing**: Similarity search → Reranking → LLM response.
* **Output**: Context-aware answers with minimized hallucinations.

---

## 🔮 Future Enhancements

* Support for multi-document indexing.
* Fine-tuned domain-specific embeddings.
* Enhanced evaluation with BLEU/ROUGE metrics.
* Web dashboard for analytics & query logs.

---

## 📂 Repository

[GitHub – RAG Project](https://github.com/its-abhijeet/RAG.git)
