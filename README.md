# LLaMA Text Summarizer

This project uses a locally hosted LLaMA model (via Ollama) to summarize text.

## Tech Stack
- FastAPI
- Streamlit
- Ollama (LLaMA)

## How to Run
1. Install dependencies:
   pip install -r requirements.txt
2. Start backend:
   uvicorn backend.main:app --reload
3. Start frontend:
   streamlit run frontend/app.py
