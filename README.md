# Deva AI: Dual-Persona Desktop Voice Assistant for Linux

![Deva AI Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Linux%20%28KDE%20Plasma%29-blue)
![Python](https://img.shields.io/badge/Python-3.10%2B-yellow)

Deva AI is a privacy-first, dual-persona desktop voice assistant built natively for Linux (KDE Plasma). It routes requests by wake word between a **fully offline local LLM** (Meta Llama 3.2 via Ollama) for private tasks and a **cloud LLM** (Google Gemini 2.5 Flash) for live web/world knowledge, wrapped in a non-blocking, multithreaded PyQt6 HUD.

## 🎥 Demo & Preview

[![Deva AI Assistant Demo](https://img.youtube.com/vi/Pg73K6MdaOE/maxresdefault.jpg)](https://www.youtube.com/watch?v=Pg73K6MdaOE)

*Click the thumbnail above to watch the demo on YouTube.*

![Deva AI UI Screenshot](screenshot.png)

---

## 🧠 Architecture (The Dual-Brain Concept)

Most voice assistants force an all-or-nothing trade-off between local privacy and cloud capability. Deva AI solves this with **explicit wake-word routing** between two distinct personas:

1. **Deva (Local Mode — Wake word: `"Deva"`):** Routes the query to a local **Meta Llama 3.2** model running via Ollama. No data leaves the machine, with zero API rate limits and full offline capability.
2. **Tara (Web Mode — Wake word: `"Google"`):** Routes the query to the **Google Gemini 2.5 Flash API** for current, real-world information a local model cannot access.

```mermaid
flowchart LR
    Mic["Microphone + Ambient Noise Calibration"] --> Worker["Background STT & Worker Thread"]
    Worker --> Router{"Wake-Word Router"}
    Router -->|Wake word: Deva| Local["Local Brain: Ollama (Llama 3.2)"]
    Router -->|Wake word: Tara| Cloud["Cloud Brain: Gemini 2.5 Flash API"]
    Local --> Audio["Dedicated Pygame Audio / TTS Thread"]
    Cloud --> Audio
    Audio -->|Instant-Kill STOP Switch| Mic
    Worker <--> UI["Main Thread: PyQt6 Frameless HUD"]
``` UI["Main Thread: PyQt6 Frameless HUD"]
```

### Key Engineering Decisions
- **Non-Blocking UI Threading:** Audio capture, speech-to-text (STT), and LLM generation run in a background worker thread so the main PyQt6 event loop never freezes during inference.
- **Interruptible Audio Engine:** TTS playback runs in a dedicated `pygame` audio thread with an instant-kill **STOP** switch to halt long responses cleanly and immediately release the microphone loop.
- **Native Linux Integration:** Uses KDE Plasma `.desktop` entries and Bash scripts to launch silently as a background user service on boot.

---

## ⚡ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python 3.10+ |
| **GUI Framework** | PyQt6 (multithreaded architecture, frameless draggable HUD, dynamic styling) |
| **AI Models** | Meta Llama 3.2 via Ollama (Local) & Google Gemini 2.5 Flash API (Cloud) |
| **Text-to-Speech (TTS)** | Microsoft `edge-tts` (neural voice, no paid API key) & `gTTS` |
| **Speech-to-Text (STT)** | `SpeechRecognition` with dynamic ambient noise calibration |
| **Audio Playback** | `pygame` (dedicated playback thread with interrupt control) |
| **System Integration** | Linux / KDE Plasma `.desktop` entries & Bash autostart scripts |

---

## ✨ Key Features

- **Explicit Wake-Word Routing:** Automatically directs requests to the local LLM (`"Deva"`) or cloud API (`"Google"`) based on the trigger word.
- **Neural Voice Output:** Uses Microsoft `edge-tts` for natural-sounding speech synthesis without requiring a paid TTS API key.
- **Frameless Desktop HUD:** Draggable desktop widget displaying live conversation transcripts and state indicators (`Listening`, `Processing`, `Idle`).
- **Instant-Kill Audio Interruption:** Dedicated `pygame` playback thread with a `STOP` trigger to cut off long monologues safely without locking the microphone.
- **KDE Plasma Autostart:** Boots quietly in the background via native Linux startup scripts.

---

## 🚀 Installation & Setup

### Prerequisites
- Linux OS *(tested on KDE Plasma)*
- Python 3.10+
- [Ollama](https://ollama.com/) installed and running

### 1. Clone the Repository
```bash
git clone [https://github.com/GodwinKS/Deva-AI.git](https://github.com/GodwinKS/Deva-AI.git)
cd Deva-AI
```

### 2. Set Up the Virtual Environment
```bash
python3 -m venv assistant_env
source assistant_env/bin/activate
pip install -r requirements.txt
```

### 3. Pull the Local Model (Llama 3.2)
Ensure Ollama is running, then pull the local model:
```bash
ollama pull llama3.2
```

### 4. Configure API Keys
Create a `.env` file in the project root and add your Google Gemini API key:
```env
GEMINI_API_KEY=your_actual_api_key_here
```

### 5. Run the Engine
```bash
python3 gui_main.py
```

---

## 👨‍💻 Developer

**Godwin K S** — B.Tech Computer Science & Engineering  
[LinkedIn](https://www.linkedin.com/in/godwinks) · [GitHub](https://github.com/GodwinKS)
