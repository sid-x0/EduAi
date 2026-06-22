# EduAI 🚀

EduAI is an AI-powered educational platform that enables users to learn smarter from video content. It extracts transcripts from YouTube videos, allows users to ask questions about the lectures in English or Hindi, and uses Google Gemini (`gemini-2.5-flash`) for precise Q&A context processing. It also features ElevenLabs-powered Text-to-Speech (TTS) integration to speak responses out loud.

---

## 🌟 Key Features

*   **Secure User Authentication**: Complete JWT-based signup and login system.
*   **Interactive Video Q&A**: Enter any YouTube URL, and chat with an AI assistant that has full context of the video lecture.
*   **Side-by-Side Video & Chat Layout**: Watch the video and ask questions concurrently in a responsive dashboard interface.
*   **Time-Segmented Transcripts**: Ability to retrieve and inspect video transcripts for specific time ranges.
*   **Gemini Q&A Integration**: Uses chunk-based context manager to feed relevant transcript sections into `gemini-2.5-flash` for high-quality, targeted answers.
*   **Voice Responses (TTS)**: Leverages ElevenLabs API to generate voice answers, playing them directly to enhance learning accessibility.

---

## 🏗️ Architecture Overview

The project is structured into three main modules:

```mermaid
graph TD
    User([User Browser]) <--> |React / Tailwind v4| Frontend[Frontend React App]
    Frontend <--> |FastAPI HTTP / JSON| Backend[Backend FastAPI Server]
    Backend <--> |MongoDB Queries| DB[(MongoDB)]
    Backend <--> |Q&A Pipeline| AI_Part[BruteForce AI Pipeline]
    AI_Part <--> |SDK Calls| Gemini[Google Gemini 2.5 Flash]
    AI_Part <--> |TTS Audio Stream| ElevenLabs[ElevenLabs TTS Engine]
```

1.  **[Frontend](file:///c:/SID/EduAi/Frontend)**: A modern, single-page React application styled with Tailwind CSS (v4) and Lucide Icons.
2.  **[Backend (FastAPI)](file:///c:/SID/EduAi/backend-2)**: High-performance Python backend managing user accounts, storing processed YouTube transcripts in MongoDB, and exposing REST endpoints.
3.  **[AI & TTS Engine](file:///c:/SID/EduAi/BruteForce_ai_part)**: A dedicated Python AI pipeline containing context chunkers, Gemini API handlers, and the audio playback system.

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React 19, Vite 7, Tailwind CSS v4, Lucide React |
| **Backend** | FastAPI, Uvicorn, Motor (Async MongoDB Driver), PyJWT, Passlib, Bcrypt |
| **Database** | MongoDB (Local/Cloud) |
| **AI / LLM** | Google Generative AI (`gemini-2.5-flash`) |
| **Audio & TTS** | ElevenLabs API, Pygame (Audio Player) |
| **APIs** | YouTube Transcript API (`youtube-transcript-api`) |

---

## 📁 Project Structure

```text
EduAi/
├── Frontend/                      # React 19 + Vite 7 + Tailwind CSS v4
│   ├── src/
│   │   ├── components/            # Reusable UI widgets (ChatBox, VideoPlayer, InputField)
│   │   ├── pages/                 # AuthPage, Dashboard, VideoChatPage
│   │   ├── utils/                 # API helpers, Constants
│   │   └── App.jsx                # Main layout and routing router
│   ├── package.json
│   └── vite.config.js
│
├── backend-2/                     # FastAPI App
│   ├── app/
│   │   ├── api/                   # Router endpoints (auth, transcript, chat)
│   │   ├── core/                  # Configurations, security, JWT helpers
│   │   ├── db/                    # MongoDB initialization (using Motor)
│   │   ├── models/                # Pydantic validation schemas
│   │   └── main.py                # FastAPI entry point
│   ├── requirements.txt
│   └── startup.py                 # FastAPI dev runner
│
└── BruteForce_ai_part/            # AI Pipeline & TTS Processing
    ├── modules/
    │   ├── context_manager.py     # Chunks transcripts for Gemini token limits
    │   ├── gemini_handler.py      # Interacts with Gemini-2.5-flash
    │   ├── gemini_pipeline.py     # Integrates Q&A context matching
    │   ├── tts_engine.py          # ElevenLabs TTS generator & Pygame playback
    │   └── tts_handler.py         # Voice triggers
    └── main_ai.py                 # CLI/Script entrypoint for the AI pipeline
```

---

## ⚙️ Getting Started & Setup

### Prerequisites

*   **Node.js** (v18 or higher)
*   **Python** (v3.9 or higher)
*   **MongoDB** (running locally on port `27017` or configured as a cloud URI)

---

### Step 1: Backend Setup

1. Navigate to the `backend-2` folder.
2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```
3. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up your environment variables. In the backend and AI module, configure your configuration keys:
   *   Configure your MongoDB connection inside [app/core/config.py](file:///c:/SID/EduAi/backend-2/app/core/config.py):
       ```python
       MONGO_URI = "mongodb://127.0.0.1:27017/"
       DATABASE_NAME = "atad"
       JWT_SECRET = "your_secret_key_here"
       ```
5. Run the FastAPI development server:
   ```bash
   python startup.py
   ```
   The backend will be live on `http://127.0.0.1:8000`.

---

### Step 2: AI & TTS Setup

1. The AI pipeline is located in `BruteForce_ai_part`. Make sure your environment has a valid API key setup for both Google Gemini and ElevenLabs.
2. In [BruteForce_ai_part/modules/gemini_handler.py](file:///c:/SID/EduAi/BruteForce_ai_part/modules/gemini_handler.py), set up your API credentials.
3. In [BruteForce_ai_part/modules/tts_engine.py](file:///c:/SID/EduAi/BruteForce_ai_part/modules/tts_engine.py), add your ElevenLabs API Key:
   ```python
   TTS_API_KEY = "your_elevenlabs_api_key_here"
   ```

---

### Step 3: Frontend Setup

1. Navigate to the `Frontend` folder.
2. Install the node packages:
   ```bash
   npm install
   ```
3. Run the Vite development server:
   ```bash
   npm run dev
   ```
4. Open your browser and go to `http://localhost:5173`.

---

## 🤖 The AI Q&A Pipeline Flow

1.  **URL Input**: The user pastes a YouTube link on the dashboard.
2.  **Transcript Retrieval**: FastAPI uses `youtube-transcript-api` to fetch subtitle segments. They are formatted as `{"text": ..., "starttime": ..., "endtime": ...}` and cached in MongoDB.
3.  **Context Chunking**: When the user posts a query, [context_manager.py](file:///c:/SID/EduAi/BruteForce_ai_part/modules/context_manager.py) splits the transcript into segments up to 150 characters to form a dense context without overloading the token window.
4.  **Answer Generation**: The context and question are sent to `gemini-2.5-flash`. The prompt instructs Gemini to be an academic assistant, responding in English (or Hindi if requested).
5.  **Audio Synthesis**: The answer text is passed to ElevenLabs, which converts it to a high-quality speech stream, and plays it immediately through Pygame.
