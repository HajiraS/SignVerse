# SignVerse 

**Real-time Indian Sign Language (ISL) recognition and translation into text and speech across 10 Indian languages.**

![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Holistic-4285F4)
![ONNX](https://img.shields.io/badge/ONNX-Runtime-005CED)
![Groq](https://img.shields.io/badge/LLM-Groq-F55036)

SignVerse streams webcam frames to a FastAPI backend over WebSockets, extracts pose and hand landmarks with MediaPipe Holistic, classifies gesture sequences with an ONNX model, and uses a Groq-hosted LLM to turn recognized glosses into fluent sentences, which are then translated and spoken aloud.

## Architecture

```mermaid
flowchart LR
    subgraph Client["Client · React + Vite"]
        CAM["Webcam"] --> UI["UI / Playback"]
    end

    subgraph Server["Server · FastAPI"]
        WS["WebSocket Handler"] --> MP["MediaPipe Holistic<br/>pose + hands + face"]
        MP --> FE["Landmark Feature Vectors"]
        FE --> ONNX["ONNX Runtime<br/>sequence classifier"]
        ONNX --> GL["Gesture Glosses"]
        GL --> LLM["Groq LLM<br/>sentence generation"]
        LLM --> TR["Translation<br/>10 languages"]
        TR --> TTS["Text-to-Speech"]
    end

    UI -- "frames" --> WS
    TR -- "text" --> UI
    TTS -- "audio" --> UI
```

## Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant B as FastAPI
    participant M as MediaPipe
    participant O as ONNX Model
    participant L as Groq LLM
    participant S as TTS

    C->>B: Open WebSocket, stream frames
    loop Per frame
        B->>M: Extract landmarks
        M-->>B: Feature vector
        B->>B: Buffer into sequence window
    end
    B->>O: Classify sequence
    O-->>B: Gesture label(s)
    B->>L: Glosses + target language
    L-->>B: Natural-language sentence
    B->>S: Synthesize speech
    B-->>C: Text + audio
```

## Features

- **Real-time inference** over a persistent WebSocket connection
- **Holistic landmark tracking** (hands, pose, face) via MediaPipe
- **Sequence classification** with ONNX Runtime for lightweight, portable inference
- **LLM sentence generation** with Groq, converting gesture glosses to grammatical text
- **Multilingual output**: text and speech in 10 Indian languages

## Tech Stack

| Layer | Stack |
|---|---|
| Frontend | React, Vite |
| Backend | Python, FastAPI, WebSockets |
| Vision | MediaPipe Holistic |
| Inference | ONNX Runtime |
| Generative AI | Groq API |
| Speech | Multilingual TTS |

## Project Structure

```text
sv/
├── backend/
│   ├── main.py            # FastAPI app + WebSocket pipeline
│   ├── requirements.txt
│   └── models/            # ONNX model artifacts
├── frontend/
│   ├── package.json
│   └── src/
├── .env.example
└── README.md
```

## Quick Start

**Prerequisites:** Python 3, Node.js + npm, a [Groq API key](https://console.groq.com)

```bash
git clone https://github.com/HajiraS/SignVerse.git
cd SignVerse
```

**Backend**

```bash
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

echo "GROQ_API_KEY=your_groq_api_key" > .env
uvicorn main:app --host 0.0.0.0 --port 8001 --reload
```

**Frontend** (new terminal)

```bash
cd frontend
npm install
npm run dev
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8001 |
| API docs | http://localhost:8001/docs |

## Configuration

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | Groq API key used for sentence generation |

Never commit `.env`, `venv/`, or `node_modules/`.



<p align="center"><b>SignVerse: making communication more inclusive, one gesture at a time. 🤟</b></p>
