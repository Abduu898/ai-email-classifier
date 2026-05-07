# 📩 AI Email / Message Classifier

![Next.js](https://img.shields.io/badge/Frontend-Next.js-black)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-green)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-blue)
![Status](https://img.shields.io/badge/Status-MVP-orange)

An AI-powered productivity tool that analyzes emails and messages and automatically classifies them into:

- Priority
- Category
- Urgency score
- Action required
- Explanation

Built as a **production-ready MVP** using Next.js, FastAPI, and OpenAI.

---

## 🚀 What it does

Paste any email or message → get instant structured AI analysis:

- Priority (High / Medium / Low)
- Category (Spam / Work / Personal / Promo / Other)
- Urgency score (0–100)
- Action required (Yes / No)
- Short explanation

---

## 🧠 Why this project exists

Inbox overload is real.

This tool helps you:
- Filter spam & noise
- Focus on important messages
- Reduce decision fatigue
- Understand urgency instantly

---

## 🏗️ Tech Stack

**Frontend**
- Next.js (React)
- Tailwind CSS

**Backend**
- FastAPI (Python)
- Pydantic

**AI**
- OpenAI GPT (structured JSON outputs)

**Deployment**
- Vercel (frontend)
- Render / Railway (backend)

---

## 🧱 Architecture

Frontend (Next.js)
        ↓
Backend API (FastAPI)
        ↓
OpenAI GPT Model
        ↓
Structured JSON Response
        ↓
Frontend Dashboard UI

---

## ⚙️ Features (MVP)
Paste email/message input
AI classification in real time
Structured JSON response
Clean dashboard UI
Fast response (<3s target)
Basic error handling
📦 API Endpoint
POST /classify

## Request

{
  "message": "Please review the contract before tomorrow."
}

## Response

{
  "priority": "High",
  "category": "Work",
  "urgency_score": 90,
  "action_required": true,
  "explanation": "Contains deadline and requires immediate attention."
}

---

## 🧪 Run locally
1. Clone repo
git clone https://github.com/your-username/ai-email-classifier.git
cd ai-email-classifier
2. Backend
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -r requirements.txt
uvicorn app.main:app --reload

## Backend:

http://localhost:8000
3. Frontend
cd frontend
npm install
npm run dev

## Frontend:

http://localhost:3000
🔐 Environment Variables

Create .env inside backend:

OPENAI_API_KEY=your_api_key_here
📈 Future Improvements (v2)
Gmail / Outlook integration
Auto-reply suggestions
Email summaries
User authentication
History dashboard
Chrome extension
Mobile app

---

## 💡 What I learned
Full-stack AI system design
FastAPI backend architecture
Prompt engineering for structured outputs
React dashboard UI
API integration with LLMs
Deployment workflow

## ⚠️ Disclaimer

This is an MVP project for learning and portfolio purposes. AI output may not always be perfect.

---

## 👨‍💻 Author

Built by Abderrahim Bahraoui
