<div align="center">

# 🧠 NeuroLink

**An AI care companion for people living with dementia, and peace of mind for the families who look after them.**

🏆 **Winner, Hack-a-Sol 2025 (IIIT Naya Raipur)**

[![Watch the demo](https://img.shields.io/badge/▶_Watch_the_demo-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/14MgIlDpJ47PESBVyKJyUGTfY6MMNbhMz/view?usp=sharing)

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-54-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-4285F4?logo=google&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask_·_FastAPI-3776AB?logo=python&logoColor=white)
![DeepFace](https://img.shields.io/badge/DeepFace-Facenet512-FF6F00)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-voice_calls-F22F46?logo=twilio&logoColor=white)

[What it does](#what-it-does) · [How the AI works](#how-the-ai-works) · [Architecture](#architecture) ·
[Run it](#getting-started) · [Team](#team) · [Roadmap](#roadmap)

</div>

---

## The problem

People with dementia forget faces, tasks and recent events, and can get lost outside the home. Caregivers
can't watch them all day, and generic brain-training games have nothing to do with the patient's own life.

**NeuroLink builds daily support from the patient's own memories.** The patient keeps a simple journal by
voice, text or photo. AI turns those entries into personal memory exercises, a companion that knows their
day, reminders that arrive as phone calls, and help recognising the people they love. The caregiver gets SOS
alerts and live location.

## What it does

| For the patient | For the caregiver |
|-----------------|-------------------|
| 🎙️ **Memory journal** by voice, text or photo; speech is transcribed automatically | 🆘 **One-tap SOS** that alerts the family |
| 🧩 **Personal memory quiz** built from their own journal entries | 📍 **Live location sharing**, updated every 10 seconds or 10 metres |
| 🃏 **Flashcards** that bring back recent moments, photos first | ⏰ **Reminders in plain Hindi or English** ("kal subah 9 baje dawa lena hai") |
| 💬 **Companion chatbot** that knows their journals, reminders and progress | 📞 **Automatic phone calls** that read each reminder aloud in a Hindi voice |
| 👨‍👩‍👧 **"Who is this?" face matching**: a photo of a relative opens the memories linked to them | 📈 **Quiz history**, saved to the profile so recall can be followed over time |
| 🧘 **Dojo**: memory quiz, matching game and a guided breathing room | 🔐 **Biometric sign-in** on the phone |

## How the AI works

Every AI feature reads the same patient profile in MongoDB: journals, family photos, quiz scores, reminders
and chats. The journal is the raw material.

### 🧩 Memory quiz: spaCy + Gemini 2.5 Flash
- **Two-stage pipeline.** spaCy extracts people, places, actions, media and natural time phrases ("later that
  morning") from each journal entry. Gemini then writes four multiple-choice questions.
- **No invented memories.** The prompt labels spaCy's output "hints, cross-check these" and the raw journal
  "ground truth". Gemini may only ask about details that appear in the entries, which matters a lot for a
  patient with memory loss.
- **Difficulty ladder.** Two easy recall questions first, so the patient isn't discouraged, then two that
  combine people, places, actions and order of events.

### 🃏 Flashcards: spaCy + Gemini 2.5 Flash
- Exactly five warm "remember this?" cards per set, with photo entries first because a photo is the
  strongest memory cue.
- Family members are named by relation ("Arun, your son…"), taken from the family's own data so the model
  can't make one up.

### 💬 Companion chatbot: Gemini 2.5 Flash with profile context
- Each reply is grounded in the patient's profile: recent journals, quiz scores, meditation sessions,
  reminders and past chats, trimmed to keep the prompt small.
- A calm, short, supportive persona that avoids medical advice. If the model fails, the patient sees a gentle
  "please try again" instead of an error.

### ⏰ Natural-language reminders: Gemini 2.5 Flash + Twilio
- One prompt decides whether the text is a reminder, resolves relative dates ("kal", "parso shaam") against
  the current time, and returns `{date, time, message}` as JSON. If there is no reminder, it returns `NO`.
- Hindi input becomes a Hinglish message, so the same text works on screen and in the phone call.
- A scheduler checks for due reminders every minute and phones the patient through Twilio, reading the
  message aloud in a Hindi (`hi-IN`) voice.

### 👨‍👩‍👧 Face matching: DeepFace (Facenet512)
- A photo is turned into a 512-dimensional face embedding and compared by cosine similarity with the
  family photos saved for that patient.
- The best match at 0.55 or above returns the person's name and the journal entry linked to them. A new
  relative works from a single photo, with no retraining.

### 🎙️ Voice journal: AssemblyAI
Speaking is far easier than typing for an elderly patient: the app records audio and AssemblyAI turns it into
the journal entry's text.

## Architecture

```mermaid
flowchart LR
    APP["📱 NeuroLink app<br/>React Native · Expo · TypeScript"] --> API["Main API · :5000<br/>auth, profiles, routing"]
    APP -->|voice notes| AAI["AssemblyAI<br/>speech to text"]
    API --> DB[("MongoDB<br/>patient profile: journals, people,<br/>reminders, quiz scores, chats")]
    API --> QZ["Memory quiz · :5001<br/>spaCy + Gemini"]
    API --> RM["Reminders · :5002<br/>Gemini"]
    API --> FC["Flashcards · :5003<br/>spaCy + Gemini"]
    API --> CB["Companion chatbot · :5004<br/>Gemini + profile"]
    API --> FM["Face matching · :8000<br/>DeepFace Facenet512"]
    CB --> DB
    FM --> DB
    CS["Call system · :5009<br/>reminder scheduler"] --> DB
    CS -->|"Twilio, Hindi voice"| PH["📞 Patient's phone"]
```

The AI features are independent Python microservices, so each one could be built, tested and restarted on its
own during the hackathon.

| Service | Folder | Port | Endpoint | Stack |
|---------|--------|------|----------|-------|
| Memory quiz | `memory-question-generator/` | 5001 | `POST /generate-memory-quiz` | Flask, spaCy, Gemini 2.5 Flash |
| Reminders | `Reminder-api-Hackasol/` | 5002 | `POST /analyze` | Flask, Gemini 2.5 Flash |
| Flashcards | `flash-card/` | 5003 | `POST /generate-flashcards` | Flask, spaCy, Gemini 2.5 Flash |
| Companion chatbot | `chat-bot/` | 5004 | `POST /chat` | Flask, Gemini 2.5 Flash, MongoDB |
| Face matching | `people matching/` | 8000 | `POST /match` | FastAPI, DeepFace (Facenet512), OpenCV |
| Reminder calls | `call-system/` | 5009 | `GET /health`, `POST /run-once` | Flask, Twilio, MongoDB |

## Tech stack

| Layer | Technology |
|-------|------------|
| Mobile app | React Native 0.81, Expo 54, TypeScript, react-native-maps, expo-local-authentication, expo-location, expo-av |
| AI services | Python, Flask, FastAPI, Google Gemini 2.5 Flash, spaCy (`en_core_web_sm`), DeepFace (Facenet512) |
| Speech and voice | AssemblyAI (speech to text), Twilio Programmable Voice (`hi-IN` text to speech) |
| Data | MongoDB, Cloudinary (journal photos) |

## Repository structure

```
NeuroLink/
├── App.tsx, index.ts            Expo app entry: sign-in, navigation, profile
├── components/                  Journal, Chatbot, Flashcards, Reminders, FaceRecognition,
│   │                            FamilyInfo, SOS, GeoLocation, ShareLocationButton, VoiceToText, Dojo
│   └── games/                   QuizGame, MemoryGame, MeditationRoom
├── src/config.ts                API base URL (EXPO_PUBLIC_API_URL)
├── memory-question-generator/   Memory quiz service (spaCy + Gemini)
├── Reminder-api-Hackasol/       Natural-language reminder service (Gemini)
├── flash-card/                  Flashcard service (spaCy + Gemini)
├── chat-bot/                    Companion chatbot service (Gemini + MongoDB)
├── people matching/             Face matching service (FastAPI + DeepFace)
└── call-system/                 Reminder call scheduler (Twilio)
```

The main API (port 5000) and the family web dashboard shown in the demo live in separate codebases.

## Getting started

**Prerequisites:** Node.js 18+, Python 3.10+, a MongoDB database, a
[Gemini API key](https://aistudio.google.com/apikey), and optionally Twilio and AssemblyAI accounts.

### 1. AI services

Each service is a small Python app. For example, the memory quiz:

```bash
cd memory-question-generator/memory-question-generator
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm              # quiz and flashcards only
python app.py                                        # http://localhost:5001
```

Repeat for the other folders. The services without a `requirements.txt` need:

| Service | Install |
|---------|---------|
| `flash-card/` | `pip install flask python-dotenv google-generativeai spacy` |
| `call-system/` | `pip install flask python-dotenv twilio pymongo` |
| `people matching/` | `pip install fastapi uvicorn python-multipart deepface opencv-python numpy requests pymongo`, then `python main.py` |

Settings are read from a `.env` file in each service folder:

| Variable | Used by |
|----------|---------|
| `GEMINI_API_KEY` | quiz, flashcards, reminders, chatbot |
| `GEMINI_MODEL` | chatbot (default `gemini-2.5-flash`) |
| `MONGODB_URI`, `MONGODB_DB` | chatbot, call system (face matching reads `MONGODB_DB`) |
| `TWILIO_SID`, `TWILIO_TOKEN`, `TWILIO_PHONE` | call system |
| `DEFAULT_COUNTRY_CODE`, `REMINDER_SCAN_INTERVAL`, `REMINDER_WINDOW_SECONDS` | call system (defaults `+91`, 60 s, 900 s) |

### 2. Mobile app

```bash
npm install
EXPO_PUBLIC_API_URL=http://<your-computer's-LAN-IP>:5000 npx expo start
```

Scan the QR code with **Expo Go** on Android or iOS. The phone and the computer must be on the same network.

## Team

Built in a team at Hack-a-Sol 2025.

| Member | Contribution |
|--------|--------------|
| [@Redhair-Shannks](https://github.com/Redhair-Shannks) | AI services: the Gemini memory quiz, flashcards and companion chatbot; Hindi/English reminder extraction and the Twilio call system; DeepFace face matching |
| [@AbhiRanjan33](https://github.com/AbhiRanjan33), [@menon107](https://github.com/menon107) | React Native app and integration |

## Roadmap

What we'd build next, now that the hackathon version works end to end:

- **Structured outputs everywhere:** Gemini JSON mode with a response schema and validation, instead of
  parsing free text.
- **Safer generation:** each quiz question cites the journal entry it came from, is checked against it, and
  can be reviewed by a caregiver.
- **Retrieval for the chatbot:** as journals grow, retrieve the most relevant entries (RAG) plus a running
  summary, instead of sending the whole profile.
- **Faster face matching:** store each relative's embedding once, and reject photos with no detectable face.
- **Privacy by design:** keys only on the server, authenticated service calls, encrypted journals, explicit
  family consent, and deletion of face data on request.
- **Caregiver dashboard:** reminder answer rates and each patient's quiz trend over time (a trend for the
  family, never a diagnosis).
- **Move to the Google Gen AI SDK** (`google-genai`), which replaces the retired `google-generativeai`.

---

<div align="center">
<sub>Built with ❤️ for accessibility, connection and care.</sub>
</div>
