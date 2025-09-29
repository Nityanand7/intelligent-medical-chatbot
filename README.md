# intelligent-medical-chatbot
Medical chatbot powered by LLMs, LangChain, Pinecone, AWS and Flask


An **AI-powered medical assistant** built with **Large Language Models (LLMs)**, **LangChain**, and **Pinecone Vector Database**, deployed via **Flask** and automated with **CI/CD pipelines on AWS using GitHub Actions**.  

This project demonstrates an **end-to-end Retrieval-Augmented Generation (RAG) pipeline** where medical documents are ingested, embedded, indexed, and queried in real-time to provide **context-aware medical answers**.  

---

![Chatbot Demo Image](readme_images/chatbot_demo.png)
![Chatbot Demo Image2](readme_images/chatbot_demo2.png)

## Tech Stack & Keywords  
- **AI / LLMs**: OpenAI GPT models, HuggingFace Embeddings  
- **LangChain**: document loaders, text splitters, prompt engineering, chains  
- **Vector Database**: Pinecone for semantic search & similarity retrieval  
- **Backend**: Flask API for deployment  
- **CI/CD & Deployment**: GitHub Actions workflows → AWS (build, test, deploy)  
- **Other**: PDF ingestion (PyPDFLoader), Conda env, dotenv for API secrets  

> **Skills demonstrated**: RAG pipelines • LLM orchestration • Prompt design • Vector search • Semantic embeddings • Flask API development • CI/CD pipelines • AWS deployment • MLOps best practices  

---

## Project Workflow  

### 1. Data Ingestion  
- Loaded PDFs using **LangChain loaders** (`PyPDFLoader`, `DirectoryLoader`).  
- Wrapped into `Document` objects with metadata.  

### 2. Text Chunking  
- Used **RecursiveCharacterTextSplitter** to split docs into overlapping chunks.  

### 3. Embedding & Vectorization  
- Generated embeddings with **HuggingFace Sentence Transformers** (`all-MiniLM-L6-v2`).  
- Configured `convert_to_numpy=False` for cross-compatibility with Torch + NumPy.  

### 4. Vector Indexing with Pinecone  
- Indexed embeddings in **Pinecone** (cosine similarity, 384-dim vectors).  
- Enabled semantic retrieval for grounding LLM answers.  

### 5. Retrieval-Augmented Generation (RAG)  
- Top-k chunks retrieved from Pinecone.  
- Combined with user query → sent to **OpenAI GPT** via LangChain → context-grounded response.  

### 6. Deployment with Flask + CI/CD  
- Wrapped chatbot pipeline in a **Flask API** for serving.  
- Automated **CI/CD with GitHub Actions**:  
  - On push, workflow builds/tests the app  
  - Deploys to AWS (EC2 / containerized environment)  
  - Ensures reliable, repeatable delivery of the chatbot  

---

## Architecture Diagram  

```
   PDFs / Docs
       ↓
 [LangChain Loaders]
       ↓
 [Text Splitter] → [Embeddings: HuggingFace]
       ↓
  [Pinecone Vector DB] ←→ [Retriever]
       ↓
  [LLM: OpenAI GPT] ← [Prompt Template]
       ↓
 Intelligent Answer
       ↓
    [Flask API]
       ↓
  [CI/CD → AWS Deployment]
```

---

## Setup & Run  

### Prerequisites  
- Python 3.12 (Conda env recommended)  
- API Keys:
  - `OPENAI_API_KEY`
  - `PINECONE_API_KEY`  

### Installation  
```bash
git clone https://github.com/Nityanand7/intelligent-medical-chatbot.git
cd intelligent-medical-chatbot

conda create -n medibot python=3.12 -y
conda activate medibot

pip install -r requirements.txt
```

### Environment Variables  
Create `.env` file:  
```
OPENAI_API_KEY=your_openai_key_here
PINECONE_API_KEY=your_pinecone_key_here
```

### Run Indexing  
```bash
python store_index.py
```

### Run Flask App  
```bash
python app.py
```
The API will be live at `http://localhost:8080`.

---

## REST API (Flask) — Examples

> Base URL: `http://localhost:8080` (or your AWS host after deployment)

### 1) Health Check
**GET** `/health`  
Quick readiness probe for load balancers and CI.

```bash
curl -s http://localhost:8080/health
```
**Response**
```json
{"status":"ok","service":"medical-chatbot"}
```

### 2) Ask the Medical Chatbot (RAG)
**POST** `/ask`  
Retrieves top-k chunks from Pinecone and generates a grounded answer with the LLM.

**Request**
```bash
curl -s -X POST http://localhost:8080/ask   -H "Content-Type: application/json"   -d '{
        "question": "What are common side effects of amoxicillin?",
        "k": 4,
        "temperature": 0.2
      }'
```
**Response**
```json
{
  "answer": "Common side effects of amoxicillin include nausea, diarrhea, and rash...",
  "sources": [
    {"source": "data/antibiotics.pdf", "score": 0.83},
    {"source": "data/side_effects.pdf", "score": 0.79}
  ],
  "usage": {"prompt_tokens": 912, "completion_tokens": 84, "total_tokens": 996}
}
```

**Notes**
- `k` (optional): number of chunks to retrieve (defaults e.g., 4 or 5).  
- `temperature` (optional): LLM sampling temperature.  
- Returns answer + **source attributions** from Pinecone metadata when available.

### 3) Index Management (optional)
If you expose an endpoint for re-indexing (off by default in many setups):

**POST** `/reindex`
```bash
curl -s -X POST http://localhost:5000/reindex
```
**Response**
```json
{"status":"ok","indexed_chunks": 1240, "index":"medical-chatbot-index"}
```

> For production, protect mutating endpoints with an API key or basic auth.

---

```

---

## Key Highlights  
- **LLM-Orchestrated RAG**: LangChain pipeline ensures grounded answers using Pinecone retrieval.  
- **Production-ready Backend**: Served via Flask API for real-world integration.  
- **Automated CI/CD**: GitHub Actions → AWS deployment pipeline ensures tested, reliable releases.  
- **Scalable Semantic Search**: Pinecone handles large-scale embeddings with millisecond retrieval.  
- **AI Engineering Skills**: Prompt engineering, embedding strategies, vector databases, deployment.  

---

## Keywords for Recruiters / Reviewers  
- **Large Language Models (LLMs)** • **LangChain** (loaders, retrievers, prompt engineering)  
- **Pinecone Vector Database** • **HuggingFace Embeddings** • **RAG**  
- **Flask API Deployment** • **CI/CD (GitHub Actions → AWS)**  
- **Semantic Search / Dense Retrieval** 

---

## Future Extensions  
- Add **Streamlit UI** for interactive use  
- Extend deployment to AWS Lambda / ECS / GCP Vertex AI  
- Monitor latency, token usage, Pinecone performance  
- Integrate domain-specific fine-tuned LLMs (LoRA/PEFT)  

---

👉 This project combines **AI engineering (LLMs + LangChain + Pinecone)** with **software engineering best practices (Flask, CI/CD, AWS)** to deliver a real-world, production-friendly **intelligent medical chatbot**.

## Attribution
This project includes modified code from [https://github.com/entbappy], licensed under the Apache 2.0 License.
