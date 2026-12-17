# VidyaGyanAI
 
A warm, bilingual **Hinglish study companion** for students of **Class 7–12** at VidyaGyan schools (run by the Shiv Nadar Foundation). Internally it goes by the name **AI-BOT** — a study buddy that talks to you like an encouraging older sibling (*bhaiya/didi*) rather than a textbook.
 
It speaks and understands natural Hinglish (Hindi + English, in Roman script), keeps replies short, cares about how the student is actually feeling, and quizzes them after every concept. It runs both as a **voice/text terminal app** and as a **web app** with speech in and audio out.
 
---
 
## What it does
 
- **Hinglish persona** — mixes Hindi and English the way Indian students actually speak, always in Roman script (never Devanagari), with rotating encouragement (*"Arre wah!", "Ekdum correct!", "Zabardast!"*).
- **Emotional check-in** — asks how the student is feeling at the start of a session; acknowledges stress or celebrates good news before jumping into study.
- **Quiz mode** — ends every explanation with one quick, syllabus-relevant question, and corrects wrong answers gently.
- **Session memory** — extracts the student's name, class and subject from the conversation and pitches explanations to their level (Class 7–8 simple, 9–10 board-aware, 11–12 JEE/NEET-aware).
- **Subject coverage** — Maths, Science (Physics/Chemistry/Biology), Social Studies, History, Geography, English, Hindi, Computer Science. Off-topic questions get a warm redirect.
- **Science-accuracy guardrails** — baked into the system prompt (e.g. osmosis always uses the raisin-in-water analogy, never sugar-in-chai; conventional vs. electron current by class level).
- **Revision mode** — on "kal exam hai", confirms the chapter, gives a 3–5 point summary, then quizzes.
- **Session logs** — every conversation is saved to `logs/` as a readable transcript.
 
---
 
## Architecture
 
The project has two independent front doors that share the same AI persona and model.
 
```
                 ┌─────────────────────────────┐
                 │   Groq API                  │
                 │   llama-3.3-70b-versatile   │
                 └──────────────┬──────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        │                                                │
┌───────────────────┐                        ┌───────────────────────────┐
│  Terminal app     │                        │  Web app                  │
│                   │                        │                           │
│  chat.py (text)   │                        │  backend/main.py (FastAPI)│
│  voice_chat.py    │                        │        ▲                  │
│    ├─ stt.py      │                        │        │ /api proxy       │
│    └─ tts.py      │                        │  frontend/ (React + Vite) │
│  config, prompt   │                        │                           │
└───────────────────┘                        └───────────────────────────┘
```
 
### 1. Terminal app (Python)
 
| File | Role |
|------|------|
| `chat.py` | Text-only chat loop in the terminal. Session state, name/class/subject extraction, logging. |
| `voice_chat.py` | Full voice loop — *listen → transcribe → AI → speak → repeat*. |
| `stt.py` | Speech-to-text via **faster-whisper** (local, offline, CPU, `small` model). Records from the mic until silence, forces English transcription so all speech comes back in Roman script (Hindi, English and Hinglish alike). |
| `tts.py` | Text-to-speech. **gTTS** primary (with a `pydub` speed-up for a natural pace, played through `pygame`), **pyttsx3** as an offline fallback. Auto-detects Hindi vs. English for the right voice. |
| `prompt.py` | The full `SYSTEM_PROMPT` defining AI-BOT's persona, tone and teaching rules. |
| `config.py` | Groq client setup and the model name. |
| `eval.py` | Runs 20 structured test cases through the model and writes the results to `findings.md`. |
| `voice_test.py` | End-to-end smoke test for the mic → Whisper → Groq → speaker pipeline. |
| `findings.md` | Saved output of an evaluation run. |
 
### 2. Web app
 
**Backend — `backend/main.py` (FastAPI)**
 
A REST API that holds its own copy of the system prompt and in-memory per-session state, and returns both the reply text and base64-encoded gTTS audio.
 
| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/chat` | POST | Send a message, get the AI reply plus optional base64 MP3 audio. |
| `/session` | POST | Update session info (name, class, subject). |
| `/log/{session_id}` | GET | Download the session transcript as plain text. |
| `/health` | GET | Health check (returns status and model). |
 
**Frontend — `frontend/` (React 18 + Vite)**
 
A single-page chat UI (`src/App.jsx`) with a class/subject sidebar, quick-action pills, an animated welcome heading, and voice input via the browser's **Web Speech API** (`hi-IN`). It plays back the audio the backend returns. In development, Vite proxies `/api/*` to the backend on `http://localhost:8000`.
 
---
 
## Tech stack
 
- **LLM:** Groq — `llama-3.3-70b-versatile`
- **Speech-to-text:** faster-whisper (terminal), Web Speech API (web)
- **Text-to-speech:** gTTS (+ pydub/pygame), pyttsx3 fallback
- **Backend:** FastAPI + Uvicorn, Pydantic
- **Frontend:** React 18, Vite
 
---
 
## Getting started
 
### Prerequisites
 
- Python 3.10+ and Node.js 18+
- A **Groq API key** → set it in a `.env` file at the project root:
  ```
  GROQ_API_KEY=your_key_here
  ```
- `ffmpeg` installed (needed by `pydub` for the TTS speed-up).
- A working microphone and speakers for voice mode.
 
### Install Python dependencies
 
```bash
# (recommended) create a virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
 
# web backend deps
pip install -r backend/requirements.txt
 
# extra deps for the terminal voice app
pip install faster-whisper sounddevice soundfile numpy pygame pyttsx3
```
 
### Run the terminal app
 
```bash
python chat.py          # text chat
python voice_chat.py    # voice chat (mic + speakers)
python voice_test.py    # verify the voice pipeline end to end
```
 
### Run the web app
 
```bash
# Terminal 1 — backend
uvicorn backend.main:app --reload --port 8000
 
# Terminal 2 — frontend
cd frontend
npm install
npm run dev
```
 
Then open the Vite dev URL (default `http://localhost:5173`).
 
---
 
## Evaluation
 
`eval.py` pushes 20 handcrafted prompts through the model — covering Hindi, English and Hinglish inputs, emotional scenarios (stress, tiredness, good news), quiz handling, off-topic redirects, subject switches, hard concepts and revision mode — and saves the model's answers, with the expected behaviour for each, to `findings.md`.
 
```bash
python eval.py
```
 
---
 
## Notes
 
- `.env`, `logs/`, `venv/` and Python caches are gitignored.
- Session state in both the terminal and web apps is **in-memory** and resets when the process restarts.
- The two apps keep separate copies of the system prompt (`prompt.py` for the terminal app, an inline copy in `backend/main.py` for the web app); keep them in sync if you edit the persona.
 
