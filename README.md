# SEC Filings Download, Processing & Financial QA System

## 📌 Overview
This project automates the **downloading, processing, indexing, and semantic question answering** over SEC filings (10-K, 10-Q, 8-K, DEF 14A, etc.) for multiple companies.

It combines:
- **Data acquisition** via [sec-api.io](https://sec-api.io)  
- **Text & table extraction** from raw HTML filings
- **Vector embeddings** using Google Generative AI
- **Vector search** with Chroma DB for semantic retrieval
- **LLM-powered Q&A** using Google Gemini + LangChain

---

## ⚙️ Features
- 📥 **Automated Filings Download** for multiple tickers and form types
- 🧹 **HTML → Clean Text Extraction**, with tables converted to JSON
- 🗂 **Section Splitting** based on SEC Item headings
- 🧩 **Chunking** for long text (1000 chars + overlap)
- 🔍 **Vector Search** with metadata filters (ticker, year, sector, form type)
- 🤖 **Intelligent Query Parsing** to route queries to the most relevant filing sections
- 📊 **Cited Answers** with filenames and section names

---

## 📂 Project Structure
```
.
|-- download_filings.py       # Fetches and saves SEC filings from sec-api
|-- process_filings.py        # HTML parsing, table → JSON, chunking, metadata
|-- build_vectorstore.py      # Embedding + Chroma DB creation
|-- query_parser.py           # Extracts metadata & builds DB filters from queries
|-- financial_qa.py           # LLM-based RetrievalQA over stored filings
|-- README.md                 # This file
|-- requirements.txt          # Python dependencies
|-- sec_filings_db/           # ChromaDB persisted vector store
|-- <Ticker>_sec_filings/     # Downloaded filings & metadata
```

---

## 📦 Installation

Make sure you have **Python 3.10+** installed.

```
pip install requests sec-api beautifulsoup4 langchain langchain-google-genai \
langchain-community chromadb pydantic numpy ipywidgets
```

---

## 🔑 API Keys
You will need:
- [SEC API Key](https://sec-api.io/)
- [Google Generative AI API Key](https://aistudio.google.com/app/apikey)

Set them in your environment before running:
```
export API_KEY="your_sec_api_key"
export GOOGLE_API_KEY="your_google_api_key"
```
(Windows PowerShell)
```
$env:API_KEY="your_sec_api_key"
$env:GOOGLE_API_KEY="your_google_api_key"
```

---

## 🚀 Usage

### 1️⃣ Download Recent Filings
```
python download_filings.py
```
Fetches 10-K, 10-Q, 8-K, DEF 14A, and insider trading forms for multiple tickers.

### 2️⃣ Process and Index Filings
```
python process_filings.py
```
- Cleans HTML  
- Extracts text & JSON tables  
- Splits into sections & chunks  
- Embeds with Google AI  
- Saves vector store in `sec_filings_db`

### 3️⃣ Ask a Financial Question
```
python financial_qa.py
```
Example prompt:
```
How do companies describe competitive advantages? What themes emerge?
```
The system:
1. Parses query → metadata filters  
2. Retrieves most relevant chunks  
3. Synthesizes high-level answer with citations

---

## 🧭 Data Flow
1. **Download**: `sec-api` → HTML + metadata  
2. **Extract & Clean**: `BeautifulSoup` + regex  
3. **Chunk & Embed**: `LangChain` splitters + Google AI Embeddings  
4. **Store**: Chroma VectorDB  
5. **Query**: LangChain + Gemini LLM + Metadata filters  
6. **Answer**: Consolidated & cited

---

## 🛠 Tech Stack
- **Python**
- **sec-api** (Filings data)
- **BeautifulSoup4** (HTML parsing)
- **LangChain** (Pipeline orchestration)
- **Google Generative AI** (Gemini LLM + Embeddings)
- **ChromaDB** (Vector store)
- **Pydantic** (Metadata model validation)
- **Regex / JSON** (Text & table processing)

---

## 📈 Advantages of this Approach
- Retrieval-Augmented Generation (RAG) → No fine-tuning needed
- Always up-to-date by reprocessing recent filings
- Highly modular → can add new tickers, forms easily
- Citeable outputs for transparency

---

## 📚 References
- [sec-api.io Documentation](https://sec-api.io/docs)
- [LangChain](https://python.langchain.com/)
- [Google AI Studio](https://aistudio.google.com)
- [BeautifulSoup Docs](https://www.crummy.com/software/BeautifulSoup/)
- [Chroma Vector Store](https://www.trychroma.com/)

---

**Author:** *Atharv Nagar*  
```
