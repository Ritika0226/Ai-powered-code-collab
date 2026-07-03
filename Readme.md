# 🚀 CodeX - AI Powered Collaborative Code Editor

CodeX is a real-time collaborative coding platform that enables developers to write, edit, review, and communicate seamlessly. It combines live code collaboration, AI-powered code review, team chat, and video calling to create an efficient development environment.

## ✨ Features

- 👨‍💻 Real-time collaborative code editor
- 🤖 AI-powered code review using Google Gemini
- 💬 Real-time team chat
- 📹 One-to-one video & audio calling (WebRTC)
- 🔐 JWT Authentication
- 👥 Team workspace management
- 📂 Project management
- ⚡ Socket.IO for real-time communication
- 🌙 Modern responsive UI
- 🔒 Secure REST APIs
- 📡 MongoDB database integration

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Redux Toolkit
- React Router
- Axios
- Tailwind CSS
- Monaco Editor
- Socket.IO Client

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JWT Authentication

### AI
- Google Gemini API

### Communication
- WebRTC
- STUN/TURN Servers

---

## 📁 Project Structure

```
CodeX
│
├── frontend
│   ├── src
│   ├── public
│   └── package.json
│
├── backend
│   ├── src
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/Ritika0226
cd codex
```

---

## Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file.

```env
PORT=8000

MONGODB_URI=your_mongodb_uri

JWT_SECRET=your_secret_key

GOOGLE_API_KEY=your_gemini_api_key

FRONTEND_URLS=http://localhost:5173

STUN_URLS=stun:stun.l.google.com:19302

TURN_URLS=

TURN_USERNAME=

TURN_CREDENTIAL=
```

Run backend

```bash
npm run dev
```

---

## Frontend Setup

```bash
cd frontend
npm install
```

Create `.env`

```env
VITE_BACKEND_URL=http://localhost:8000
```

Run frontend

```bash
npm run dev
```

---

## 🌐 Application URLs

Frontend

```
http://localhost:5173
```

Backend

```
http://localhost:8000
```

---



## Future Improvements

- Screen sharing
- Voice channels
- Multiple AI models
- Dark & Light themes
- Notifications
- File uploads
- Deployment support

---

## Author

**Ritika Chaurasiya**

GitHub:
https://github.com/Ritika0226





⭐ If you found this project helpful, consider giving it a star."# Ai-powered-code-collab" 
