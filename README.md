# 🎬 AI Video Assistant

Turn any video or audio (YouTube URL or local file) into a transcript, summary, action items, key decisions, open questions — and **chat with your video** using RAG-powered Q&A.

---

## 📸 Screenshots

### Web UI (Streamlit)
![AI Video Assistant Dashboard](assets/screenshots/home.png)

### REST API Docs (FastAPI)
![FastAPI Swagger Docs](assets/screenshots/api_docs.png)

---

## ✨ What It Does

1. **Downloads & converts audio** from YouTube/video URLs (`yt-dlp` + `ffmpeg`) or uploaded files.
2. **Transcribes speech to text** using **Whisper** (local) or **Sarvam AI** (cloud).
3. **Analyzes the transcript** with an LLM (**Groq** / **Mistral**) to generate a title, summary, action items, key decisions, and open questions.
4. **Builds a RAG chatbot** using **ChromaDB** + `all-MiniLM-L6-v2` embeddings so you can ask questions about the video.
5. **Saves history** in SQLite so you can revisit past analyses anytime.

---

## 🛠 Tech Stack

- **Frontend:** Streamlit
- **Backend:** FastAPI + Uvicorn
- **Speech-to-Text:** OpenAI Whisper (local) / Sarvam AI
- **LLM & RAG:** LangChain, Groq / Mistral, Sentence-Transformers (`all-MiniLM-L6-v2`), ChromaDB
- **Database:** SQLite (SQLAlchemy)

---

## 🚀 How to Run Locally

### Prerequisites
- **Python 3.10+**
- **FFmpeg** installed and available on your system `PATH`

### 1. Clone the repository
```powershell
git clone https://github.com/tejasvatpt/AI-video-assistant---Transcription-engine-and-RAG-Chatbot.git
cd AI-video-assistant---Transcription-engine-and-RAG-Chatbot
```

### 2. Create & activate a virtual environment
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```
*(On macOS/Linux: `source .venv/bin/activate`)*

### 3. Install dependencies
```powershell
pip install -r backend/requirements.txt
pip install -r frontend/requirements.txt
```

### 4. Create a `.env` file in the project root
```env
# LLM Provider (at least one required)
GROQ_API_KEY=your-groq-api-key
# MISTRAL_API_KEY=your-mistral-api-key

# Speech-to-Text
WHISPER_MODEL=small
# SARVAM_API_KEY=your-sarvam-api-key   # Required only if using Sarvam STT
```

### 5. Start the Backend (Terminal 1)
```powershell
uvicorn api.app:app --app-dir backend --reload --port 8000
```
- API Docs: `http://localhost:8000/docs`

### 6. Start the Frontend (Terminal 2)
```powershell
.\.venv\Scripts\Activate.ps1
streamlit run frontend/main.py
```
- Web App: `http://localhost:8501`
