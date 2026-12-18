# ChattersSocket — Real-time Chat, Voice & Video

A full-fledged real-time communication platform — not just a chat app. Private and group messaging, **WebRTC video & audio calling**, voice messages, media sharing, push notifications, and a Redis-backed Socket.IO server, with a React PWA client.

🌐 **Live Demo:** [chatter.documentra.app](https://chatter.documentra.app/)

---

## Features

### Messaging
- **Private chat** — 1:1 messaging with typing indicators, read/delivery status, message history sync on reconnect, chat delete & restore
- **Group chat** — group conversations with custom group profile pictures
- **Rich media** — image/file sharing with client-side compression (`browser-image-compression`) before upload
- **Voice messages** — record, waveform preview & playback via `wavesurfer.js`
- **Message actions** — delete chat, undelete chat, live chat history updates

### Calls (WebRTC)
- **Video & audio calls** between users, signaling orchestrated over Socket.IO
- Call UI built with React — camera preview, controls, and call state management

### Platform
- **JWT authentication** — signup, login, logout, password reset via email (`nodemailer`)
- **Firebase Cloud Messaging** — push notifications to web clients (Firebase client SDK + Admin SDK)
- **Cloudinary** — media asset storage and delivery
- **Redis** — Socket.IO adapter/state for horizontal scaling
- **Supabase** — supplementary data layer
- **Rate limiting** — `express-rate-limit` on the HTTP API
- **PWA** — installable client with service worker support
- **Auto-login / session resume** — socket-level session restoration

---

## Tech Stack

| Layer | Tech |
|---|---|
| Client | React 19, Vite, Socket.IO Client, Firebase SDK, WaveSurfer.js, Axios, Formik + Yup, Radix UI, Tailwind-style utilities |
| Server | Node.js, Express 5, Socket.IO 4, JWT, bcrypt, Multer, Cloudinary, Firebase Admin, Nodemailer, Redis |
| Realtime | Socket.IO (private chat, group chat, call signaling, presence, typing) |
| Media | WebRTC (calls), Cloudinary (uploads), local `uploads/` fallback |
| Infra | Vercel (client), Node host (server), Redis, Firebase FCM |

---

## Project Structure

```
├── client/                  # React + Vite PWA
│   └── src/
│       ├── Components/
│       │   ├── Auth/        # Login / signup / password reset
│       │   ├── PrivateChat/ # 1:1 chat UI
│       │   ├── GroupChat/   # Group chat UI
│       │   ├── Call/        # Video/audio call UI
│       │   ├── FCM/         # Push notification handling
│       │   └── PWA/         # Service worker / install prompt
│       ├── context/         # App state (auth, socket, chat)
│       └── App.jsx
│
├── server/                  # Express + Socket.IO backend
│   ├── index.js             # HTTP server + Socket.IO bootstrap
│   ├── Routes/              # REST: auth, profile, uploads, groups
│   ├── socket/
│   │   ├── PrivateChat/     # 1:1 messaging, history, delete/restore
│   │   ├── groupChat.js     # Group messaging + member management
│   │   ├── Calls/videoCall.js # WebRTC call signaling
│   │   └── AutoLogin/       # Session resume on reconnect
│   ├── config/              # DB / service configuration
│   └── utils/               # Helpers (tokens, upload handling)
│
└── index.html, test.js      # Legacy/root artifacts
```

---

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (or your configured datastore)
- Redis (for Socket.IO scaling — optional for single instance)
- Cloudinary account (media uploads)
- Firebase project (FCM push notifications)

### Server

```bash
cd server
npm install
cp .env.example .env   # fill in your credentials (see server/.env for the full key list)
npm start              # http://localhost:3000
```

### Client

```bash
cd client
npm install
cp .env.example .env   # set VITE_API_URL / socket URL to your server
npm run dev            # http://localhost:5173
```

### Environment variables (server)

Key variables the server expects (see `server/.env` for the complete list — **never commit real secrets**):

- `PORT`, `MONGODB_URI` / DB config, `JWT_SECRET`
- `CLOUDINARY_*` — media uploads
- `FIREBASE_*` / service-account fields — FCM push
- `REDIS_URL` — adapter/presence (optional)
- SMTP vars (`nodemailer`) — password reset emails

Client expects `VITE_*` env vars pointing at the API/socket server (see `client/.env`).

---

## Architecture Notes

- **Socket.IO namespaces/modules** keep concerns separated: `PrivateChat`, `groupChat`, `Calls/videoCall`, and `AutoLogin` each register their own event handlers on the shared `io` instance.
- **Signaling vs. media**: WebRTC SDP/ICE exchange happens over Socket.IO events; actual audio/video flows peer-to-peer via WebRTC.
- **Reconnect resilience**: `AutoLogin` restores sessions and `sendUpdatedChatHistory` resyncs missed messages when a client rejoins.
- **Stateless REST + stateful sockets**: auth/profile/uploads are REST; everything realtime is socket events.

---

## Live

- **App:** https://chatter.documentra.app/
- **Repo:** https://github.com/salimkhandev/ChattersSocket

---

*Built as a full-stack realtime systems project — Socket.IO, WebRTC, JWT auth, FCM push, Redis scaling, and a React PWA.*
