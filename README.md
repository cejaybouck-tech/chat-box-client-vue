# Chat Box Vue Client

A modern, real-time chat client built with Vue 3 and Vite. Designed to connect seamlessly with the [Chat Box Go Server](https://github.com/cejaybouck-tech/chat-box-go-server) via WebSockets.

[![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![WebSockets](https://img.shields.io/badge/WebSockets-010101?logo=websocket)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

---

## Features

- 🔐 User Authentication (username/password)
- 💬 Real-time messaging via WebSockets
- 👥 Online users list
- 🔄 Auto-scroll to newest messages
- 📱 Responsive UI with Tailwind CSS
- 🚀 Fast Dev (Vite hot reload)

## Repo

GitHub: https://github.com/cejaybouck-tech/chat-box-client-vue

This client is built to work with the [Chat Box Go Server](https://github.com/cejaybouck-tech/chat-box-go-server).

---

## Quick Start

### Prerequisites
- Node.js 18+
- A running [Chat Box Go Server](https://github.com/cejaybouck-tech/chat-box-go-server)

### 1) Clone & Install
```bash
git clone https://github.com/cejaybouck-tech/chat-box-client-vue.git
cd chat-box-client-vue
npm install
```

### 2) Configure WebSocket URL
Update the WebSocket URL in `src/App.vue`:
```js
const WS_URL = 'ws://192.168.0.202:8080/chat' // change to your server
```

### 3) Start Dev Server
```bash
npm run dev
```
Open http://localhost:5173

---

## Tech Stack

| Layer      | Technology               |
|------------|---------------------------|
| Framework  | Vue 3 (Composition API)   |
| Build Tool | Vite                      |
| Styling    | Tailwind CSS              |
| Transport  | WebSockets                |

---

## WebSocket Messages

### Authenticate
```jsonc
{ "type": "authenticate", "username": "alice", "password": "secret" }
```

### Send Message
```jsonc
{ "type": "message", "text": "Hello!", "username": "alice" }
```

### Presence & Users
- `user_joined` / `user_left`
- `users`: `["alice", "bob"]`

---

## Project Structure
```
chat-client-vue/
├─ src/
│  ├─ App.vue
│  ├─ main.js
│  └─ style.css
├─ index.html
├─ tailwind.config.js
├─ postcss.config.js
├─ vite.config.js
└─ package.json
```

---

## Build
```bash
npm run build
```
Output in `dist/`.

---

## Related
- Server: https://github.com/cejaybouck-tech/chat-box-go-server
- React Client: https://github.com/cejaybouck-tech/chat-box-client-react
