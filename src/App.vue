<script setup>
import { ref, onBeforeUnmount, nextTick, watch } from "vue";

/* address to chat server */
const WS_URL = "ws://192.168.0.202:8080/chat";

const username = ref("");
const password = ref("");
const isLoggedIn = ref(false);
const messages = ref([]);
const inputMessage = ref("");
const messagesContainer = ref(null);
const users = ref([]);
const error = ref("");

// Auto-scroll to bottom when messages change
watch(
  () => messages.value.length,
  async () => {
    await nextTick();
    const el = messagesContainer.value;
    if (el) el.scrollTop = el.scrollHeight;
  }
);

let socket /** @type {WebSocket | null} */ = null;

function connect() {
  if (
    socket &&
    (socket.readyState === WebSocket.OPEN ||
      socket.readyState === WebSocket.CONNECTING)
  )
    return;
  socket = new WebSocket(WS_URL);

  socket.addEventListener("open", () => {
    isLoggedIn.value = true;
    const loginPayload = {
      type: "authenticate",
      username: username.value,
      password: password.value,
    };
    try {
      socket?.send(JSON.stringify(loginPayload));
    } catch {}
  });

  socket.addEventListener("message", (evt) => {
    try {
      const payload = JSON.parse(evt.data);
      console.log(payload);

      if (payload === null) return;

      // handle error
      if (payload.type === "auth_response") {
        console.log(payload.message);
        error.value = payload.message;
        return;
      }

      // Update users list if provided by server
      //example: {type: "users", users: {username, username2}}
      if (payload.type === "users" && Array.isArray(payload.users)) {
        users.value = payload.users;
        return;
      }

      // Handle user join
      //example: {type: 'user_joined', uname: 'Name'}
      if (payload.type === "user_joined") {
        messages.value.push({
          username: "",
          message: `${payload.username} has joined the chat.`,
        });
        if (!users.value.includes(payload.username))
          users.value = [...users.value, payload.username];
        return;
      }

      //handle user leave
      //example: {type: 'user_left', uname: 'Name'}
      if (payload.type === "user_left") {
        messages.value.push({
          username: "",
          message: `${payload.username} has left the chat.`,
        });
        users.value = users.value.filter((u) => u !== payload.username);
        return;
      }

      // Chat messages
      if (payload.type === "message" && typeof payload.message === "string") {
        messages.value.push({
          username: payload.username,
          message: payload.message,
        });
      }
    } catch (error) {
      console.log("Error: ", error);
      console.log("Message Failed: ", String(evt.data));
    }
  });

  socket.addEventListener("close", () => {
    isLoggedIn.value = false;
  });

  socket.addEventListener("error", (evt) => {
    console.log("Server Error: ", error);
    console.log("Message: ", String(evt.data));
  });
}

function login() {
  if (!username.value || !password.value) return;
  connect();
}

function sendMessage() {
  if (!inputMessage.value.trim()) return;
  const payload = {
    type: "message",
    username: username.value,
    message: inputMessage.value,
  };

  try {
    socket?.send(JSON.stringify(payload));
  } catch {}
  inputMessage.value = "";
}

function logout() {
  try {
    socket?.close();
  } catch {}
  socket = null;
  isLoggedIn.value = false;
  messages.value = [];
  password.value = "";
}

onBeforeUnmount(() => {
  try {
    socket?.close();
  } catch {}
  socket = null;
});
</script>

<template>
  <div class="min-h-screen flex items-center justify-center p-4">
    <div class="w-full max-w-2xl">
      <div class="bg-white shadow rounded-lg p-6">
        <h1 class="text-2xl font-semibold mb-4">Chat Client</h1>

        <!-- Login View -->
        <div v-if="!isLoggedIn" class="space-y-4">
          <p v-if="error" class="text-red-600">{{ error }}</p>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1"
              >Username</label
            >
            <input
              v-model="username"
              type="text"
              class="w-full rounded-md border-gray-300 focus:border-blue-500 focus:ring-blue-500"
              placeholder="Enter username"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1"
              >Password</label
            >
            <input
              v-model="password"
              type="password"
              class="w-full rounded-md border-gray-300 focus:border-blue-500 focus:ring-blue-500"
              placeholder="Enter password"
            />
          </div>
          <button
            @click="login"
            class="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-2 px-4 rounded-md"
          >
            Login
          </button>
        </div>

        <!-- Chat View -->
        <div v-else class="flex flex-col h-[70vh]">
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-x-1 text-sm text-gray-600">
              <p>Logged in as:</p>
              <p class="font-bold text-blue-700 text-lg">{{ username }}</p>
            </div>
            <button
              @click="logout"
              class="text-red-600 hover:text-red-700 text-sm font-medium"
            >
              Logout
            </button>
          </div>

          <!-- Online users -->
          <div class="mb-3 border rounded-md p-3 bg-gray-50">
            <div class="text-sm font-medium mb-2">
              Online users ({{ users.length }})
            </div>
            <div class="flex flex-wrap gap-2">
              <span
                v-for="u in users"
                :key="u"
                class="text-xs bg-white border rounded px-2 py-1"
                >{{ u }}</span
              >
            </div>
          </div>

          <!-- Messages area -->
          <div
            ref="messagesContainer"
            class="flex-1 overflow-y-auto border rounded-md p-3 bg-gray-50 space-y-2"
          >
            <template v-if="messages.length">
              <div v-for="(m, idx) in messages" :key="idx" class="">
                <span
                  v-if="m.username"
                  class="font-semibold"
                  :class="
                    m.username === username ? 'text-blue-700' : 'text-gray-800'
                  "
                  >{{ m.username }}:</span
                >
                <span class="ml-2 break-words">{{ m.message }}</span>
              </div>
            </template>
            <div v-else class="text-gray-400 text-sm">No messages yet</div>
          </div>

          <!-- Input area -->
          <div class="mt-3">
            <label class="block text-sm font-medium text-gray-700 mb-1"
              >Message</label
            >
            <textarea
              v-model="inputMessage"
              rows="3"
              class="w-full rounded-md border-gray-300 focus:border-blue-500 focus:ring-blue-500"
              placeholder="Type your message"
              @keyup.enter.exact.prevent="sendMessage"
            ></textarea>
            <button
              @click="sendMessage"
              class="mt-2 w-full bg-green-600 hover:bg-green-700 text-white font-medium py-2 px-4 rounded-md"
            >
              Send Message
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/**** No component-scoped CSS; all styling via Tailwind classes ****/
</style>
