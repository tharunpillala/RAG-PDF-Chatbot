# 📄 Multi-PDF Chatbot Using RAG

An AI-powered conversational chatbot that allows users to upload multiple PDF documents and ask questions based on their content using Retrieval-Augmented Generation (RAG).

## 🚀 Project Overview

This project uses RAG architecture to extract information from PDF documents, convert text into vector embeddings, and retrieve relevant information to answer user questions.

Users can interact with their uploaded PDFs through a simple Streamlit web interface.

## 🛠️ Technologies Used

- **Python** – Core programming language
- **Streamlit** – Web application interface
- **LangChain** – LLM application framework
- **Google Gemini** – Text embeddings
- **Groq** – LLM inference and response generation
- **FAISS** – Vector database for similarity search
- **PyPDF** – PDF text extraction

## ✨ Features

- Upload multiple PDF documents.
- Extract text from PDF files.
- Split documents into smaller text chunks.
- Generate vector embeddings using Google Gemini.
- Store and retrieve embeddings using FAISS.
- Retrieve relevant PDF content using similarity search.
- Generate answers using Groq LLM.
- Maintain conversation history for follow-up questions.

## 🏗️ Project Architecture

1. Upload PDF documents.
2. Extract text using PyPDF.
3. Split text into smaller chunks.
4. Generate embeddings using Google Gemini.
5. Store embeddings in FAISS.
6. Retrieve relevant chunks based on user questions.
7. Pass retrieved context to Groq LLM.
8. Generate answers through the Streamlit interface.

## 📂 Project Structure

```text
RAG-PDF-Chatbot/
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/tharunpillala/RAG-PDF-Chatbot.git
```

### 2. Navigate to the project directory

```bash
cd RAG-PDF-Chatbot
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure API keys

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Never upload your `.env` file to GitHub.

### 7. Run the application

```bash
streamlit run app.py
```

## 🔑 API Requirements

- Groq API key for LLM responses.
- Google Gemini API key for text embeddings.

## 👨‍💻 Author

**Pillala Tharun**

GitHub: [@tharunpillala](https://github.com/tharunpillala)

---

⭐ If you find this project interesting, consider giving it a star!
