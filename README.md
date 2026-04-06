# AI Chat Angular 🤖

A full-stack AI-powered chat application built with Angular, Node.js, and Groq AI.

## 🚀 Features
- Real-time AI chat powered by Groq (LLaMA 3.3 70B)
- JWT Authentication (secure routes)
- Chat history saved per user
- Angular frontend with clean chat UI
- RESTful Node.js + Express backend
- Context-aware conversations (chat history maintained)
- Domain-specific AI (Angular Mentor)

## 🛠️ Tech Stack
| Frontend | Backend | AI |
|----------|---------|-----|
| Angular 17+ | Node.js | Groq API |
| TypeScript | Express.js | LLaMA 3.3 70B |
| RxJS | JWT Auth | Context Management |

## 📁 Project Structure
├── frontend/          # Angular App
│   ├── src/
│   │   ├── components/chat/
│   │   └── services/chat.service.ts
└── backend/           # Node.js API
├── src/
│   ├── controllers/chat.controllers.js
│   ├── routes/chat.route.js
│   └── middleware/auth.middleware.js


## ⚙️ Setup

### Backend
```bash
cd backend
npm install
# .env mein GROQ_API_KEY aur PORT add karo
node app.js
```

### Frontend
```bash
cd frontend
npm install
ng serve
```

## 🌐 Live Demo
[Deployed Link Here]
