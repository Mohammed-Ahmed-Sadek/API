# ChatFlow-API-Node

A simple AI-powered chat application built with Node.js that connects to multiple AI models through the AgentRouter API gateway.

## ✨ Features

* Real-time AI chat in the terminal
* Supports multiple AI models (Claude, DeepSeek, GPT, etc.)
* Fast HTTP requests using Axios
* Environment variable support with dotenv
* Clean async/await architecture

---

# 🚀 Getting Started

## Prerequisites

* Node.js v18 or later
* An AgentRouter API Key → agentrouter.org

## Installation

```bash
git clone https://github.com/USERNAME/ChatFlow-API-Node.git
cd ChatFlow-API-Node
npm install
```

Open `.env` and add your API key:

```env
AGENT_ROUTER_API_KEY=YOUR_AGENT_ROUTER_KEY
```

Then run:

```bash
node index.js
```

# 💬 Usage

Type your message directly in the terminal and receive AI-generated responses instantly.

Example:

```bash
You: Hello
AI: Hi! How can I help you today?
```

---

# 🛠 Technologies Used

* Node.js
* Axios
* dotenv
* AgentRouter API

# 📄 License

This project is licensed under the MIT License.
