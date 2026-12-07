# SignVerse

**Real-time Indian Sign Language (ISL) → Text → Speech Translator**

SignVerse converts live hand signs into natural language sentences and spoken audio across 10 Indian languages using MediaPipe Holistic landmarks + a sequence model, LLMs, and low-latency WebSockets.

## Features

- Real-time ISL recognition from webcam
- MediaPipe Holistic landmark extraction + sequence classification
- Hands-free auto start/stop detection
- Natural sentence generation (Groq)
- Multilingual Text-to-Speech (10 languages)
- Clean modern UI

## Project Structure

SignVerse/

├── backend/ # FastAPI + MediaPipe + ONNX model

│ ├── main.py

│ ├── requirements.txt

│ └── models/

│ ├── best.onnx

│ └── class_names.json

├── frontend/ # React + Vite

└── README.md

## Quick Start

### 1. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Create .env file
cp ../.env.example .env
# Edit .env and add your GROQ_API_KEY

uvicorn main:app --host 0.0.0.0 --port 8001 --reload

cd frontend
npm install
npm run dev
```
