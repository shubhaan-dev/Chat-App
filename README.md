# 💬 Connect: Real-Time Chat App

A full-stack, real-time 1-to-1 messaging app. Users register, log in with JWT authentication, pick another user, and chat instantly. Messages are persisted in MongoDB and delivered live over WebSockets, with online/offline presence.

> Built as a solo project to learn real-time communication, authentication, and full-stack TypeScript.

---

## ✨ Features

- **Authentication:** register and login with hashed passwords (bcrypt) and JWT (7-day expiry)
- **Protected routes:** chat page is only reachable with a valid token (frontend guard + backend `protect` middleware)
- **Real-time messaging:** instant delivery via Socket.IO
- **Online presence:** live green-dot indicator for users who are currently connected
- **Persistent history:** messages and conversations stored in MongoDB
- **Conversation previews:** sidebar shows the last message per chat
- **Responsive dark UI:** built with Tailwind CSS v4
- **Landing page:** hero, features and CTA sections

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router, Tailwind CSS v4, socket.io-client |
| Backend | Node.js, Express 5, TypeScript, Socket.IO |
| Database | MongoDB, Mongoose |
| Auth | JSON Web Tokens (`jsonwebtoken`), `bcryptjs` |
| Tooling | ts-node-dev, ESLint, Git |

---

## 🏗 Architecture

```
┌──────────────┐   REST (JWT)    ┌──────────────────┐      ┌──────────┐
│  React Client│ ──────────────▶ │  Express API     │ ───▶ │ MongoDB  │
│  (Vite, TS)  │                 │  /api/auth       │      └──────────┘
│              │ ◀────────────── │  /api/chat       │
│              │                 └──────────────────┘
│              │   WebSocket     ┌──────────────────┐
│              │ ◀─────────────▶ │  Socket.IO       │
└──────────────┘                 │  (online users)  │
                                 └──────────────────┘
```

**Message flow**

1. Sender's client calls `POST /api/chat/messages` (JWT in header).
2. Server saves the message and updates the conversation's `lastMessage`.
3. Client emits a `sendMessage` socket event.
4. Server looks up the receiver's socket and emits `receiveMessage`.
5. Receiver's UI appends the message live. If they were offline, history loads from MongoDB when they open the chat.

---

## 📁 Project Structure

```
Chat App/
├── src/                      # Frontend
│   ├── Pages/                # LandingPage, LogInPage, RegisterPage, ChatPage
│   ├── components/           # Sidebar, ChatItem, MessageBubble, MessageInput, ProtectedRoute, ...
│   ├── config.ts             # API base URL
│   ├── socket.ts             # Socket.IO client instance
│   ├── App.tsx               # Routes
│   └── main.tsx
├── Server/                   # Backend
│   └── src/
│       ├── config/db.ts      # MongoDB connection
│       ├── controllers/      # authController, chatController
│       ├── middleware/       # authMiddleware (JWT protect)
│       ├── models/           # User, Conversation, Message
│       ├── routes/           # authRoutes, chatRoutes
│       └── server.ts         # Express + Socket.IO entry point
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- A MongoDB instance (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### 1. Clone

```bash
git clone https://github.com/shubhaan-dev/Chat-App.git
cd Chat-App
```

### 2. Backend setup

```bash
cd Server
npm install
```

Create `Server/.env`:

```env
PORT=5050
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_secret
```

Start the server:

```bash
npm run dev
```

The API runs at `http://localhost:5050`.

### 3. Frontend setup

In a new terminal, from the project root:

```bash
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

> The API URL is currently set in `src/config.ts` and `src/socket.ts` (`http://localhost:5050`). Update both when deploying.

### 4. Try it

1. Open the app in two different browsers (or one normal and one incognito window).
2. Register two accounts.
3. Select the other user in the sidebar and start chatting.

---

## 📡 API Reference

Base URL: `http://localhost:5050/api`

### Auth

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Create an account, returns user + token |
| POST | `/auth/login` | Log in, returns user + token |

### Chat (requires `Authorization: Bearer <token>`)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/chat/users` | List all users except the current one |
| GET | `/chat/conversations` | List the current user's conversations |
| POST | `/chat/conversations` | Start or fetch a conversation (`{ otherUserId }`) |
| GET | `/chat/messages/:conversationId` | Get messages for a conversation |
| POST | `/chat/messages` | Send a message (`{ conversationId, text }`) |

### Socket events

| Event | Direction | Payload |
|---|---|---|
| `addUser` | client → server | `userId` |
| `getOnlineUsers` | server → clients | `string[]` of online user IDs |
| `sendMessage` | client → server | `{ conversationId, senderId, receiverId, text, messageId }` |
| `receiveMessage` | server → client | `{ conversationId, senderId, text, _id }` |

---

## 🗄 Data Models

- **User:** `name`, `email` (unique), `password` (hashed)
- **Conversation:** `participants[]` (User refs), `lastMessage`
- **Message:** `conversationId`, `sender`, `text`

All models include `createdAt` / `updatedAt` timestamps.

---

## ⚠️ Known Limitations

This is a learning project. Current gaps I'm aware of:

- Socket connections are not JWT-authenticated yet (user ID is sent by the client)
- Conversation and message routes don't verify the user is a participant of the conversation
- Message history is not paginated
- Online users are tracked in server memory (single instance, one socket per user)
- No automated tests
- API URLs are hardcoded for localhost

---

## 🗺 Roadmap

- [ ] Authenticate Socket.IO with the JWT during handshake
- [ ] Participant checks on conversation and message endpoints
- [ ] Environment-based API URLs (`VITE_API_URL`) and deployment
- [ ] Cursor-based message pagination with auto-scroll
- [ ] Typing indicators and read receipts
- [ ] Unread message counts
- [ ] Group chats
- [ ] File and image sharing
- [ ] Emoji picker
- [ ] Unit and integration tests
- [ ] Redis adapter for horizontal scaling

---

## 📸 Screenshots

_Add screenshots here: landing page, login, chat window._

---

## 👤 Author

**Md Kaif**

- GitHub: [@shubhaan-dev](https://github.com/shubhaan-dev)

---

## 📄 License

This project is licensed under the ISC License.
