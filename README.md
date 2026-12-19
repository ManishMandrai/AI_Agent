<div align="center">

# 🤖 WhatsApp AI Agent

### Stop losing customers on WhatsApp.
An AI assistant on your existing WhatsApp number that answers customers in seconds, 24×7, in **Hindi, English and Hinglish**.

[![Website](https://img.shields.io/badge/🌐_manishai.xyz-6C8EEF?style=for-the-badge)](https://manishai.xyz)
[![Email](https://img.shields.io/badge/hello@manishai.xyz-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hello@manishai.xyz)

![Node](https://img.shields.io/badge/Node.js_18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![WhatsApp](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)

</div>

---

## 💼 For Businesses

A customer messages at 11 pm and the reply comes next morning, by which time they've bought elsewhere. Your team answers "rate kya hai?" fifty times a day. This assistant fixes that.

It replies with **your prices, your offers, your tone**, and you can pause it any time to take over a chat.

| Business | Customer says | The assistant |
|---|---|---|
| 🏪 **Shop / Manufacturer** | "Rate kya hai? Bulk milega?" | Shares prices, asks quantity and city |
| 🏥 **Clinic / Service** | "Kal appointment mil sakta hai?" | Answers timings and availability |
| 🏢 **Corporate / B2B** | "Need a quote for 500 units." | Collects company and requirement |

**Same codebase, trained on your business.** Everything about a business lives in one config file, so a new client needs no core code changes.

> **Built per client:** lead capture, bookings, follow-ups and daily summaries are set up as add-ons for a client, and are not part of this open-source core yet (see [Roadmap](#-roadmap)). Details at [manishai.xyz](https://manishai.xyz).

---

## ✨ Features

- **WhatsApp Cloud API**: webhook verification, incoming messages, replies, typing indicator
- **LLM replies via Groq**: default model `openai/gpt-oss-120b`, set with `AI_MODEL`
- **Config-driven persona**: the system prompt is generated from a per-business file
- **Multilingual**: replies in the customer's language and script (English, Hindi in Devanagari, Hinglish), and switches when they do
- **Conversation memory**: per-customer history with a message cap, inactivity TTL and periodic cleanup
- **Human-like timing**: typing indicator plus a length-based delay with jitter, minus time already spent waiting on the LLM
- **Owner controls**: the admin number sends `#pause` / `#resume` to turn auto-replies off or on
- **Meta compliance pages**: `/privacy`, `/terms`, `/data-deletion`, generated from the business file
- **Fast webhook ack**: returns `200` to Meta immediately and processes afterward, so Meta doesn't retry

---

## ⚙️ How It Works

```
Customer ─► WhatsApp ─► Meta Cloud API ─► POST /webhook (Express)
                                               │
                                       handleMessage (bot.js)
                                ┌──────────────┼───────────────┐
                                ▼              ▼               ▼
                           memory.js      ai.js (Groq)     whatsapp.js
                        (chat history)   (prompt + history) (typing + send)
```

1. Meta posts a message event to `/webhook`, and the server answers `200` at once.
2. `bot.js` skips non-text messages, handles admin commands and respects the paused state.
3. The message goes into that customer's history and the typing indicator is shown.
4. `ai.js` sends the system prompt plus recent history to Groq.
5. After a length-based delay, the reply is sent through the Graph API and saved to memory.

```
.
├── server.js        # Express app: webhook, legal pages, health check
├── bot.js           # One incoming message: commands, memory, AI call, typing delay
├── ai.js            # Groq client: prompt + history -> reply
├── prompt.js        # Builds the system prompt from the business file
├── memory.js        # In-memory history with TTL and cleanup
├── whatsapp.js      # Graph API helpers: send message, typing indicator
├── pages.js         # Privacy / terms / data-deletion HTML
├── send-test.js     # Verifies your WhatsApp credentials
└── business/        # index.js loader + manishai.js example config
```

---

## 🚀 Quick Start

**Needs:** Node.js 18+, a Meta WhatsApp Business app (phone number ID and access token), a [Groq API key](https://console.groq.com), and a public HTTPS URL (a deployed server, or ngrok in development).

```bash
git clone https://github.com/ManishMandrai/AI_Agent.git
cd AI_Agent && npm install
npm start          # or: npm run dev (auto-restart)
```

Create a `.env`:

```env
WHATSAPP_PHONE_NUMBER_ID=...
WHATSAPP_ACCESS_TOKEN=...
WHATSAPP_WEBHOOK_VERIFY_TOKEN=any_secret_you_choose
GRAPH_API_VERSION=v21.0
GROQ_API_KEY=...
ADMIN_WHATSAPP_NUMBER=91XXXXXXXXXX   # optional: enables #pause / #resume
BUSINESS=manishai                    # optional: file in business/
AI_MODEL=openai/gpt-oss-120b         # optional
PORT=3000                            # optional
```

**Check credentials:** set `WHATSAPP_TEST_RECIPIENT` and run `node send-test.js`.

**Connect Meta:** in the dashboard, go to *WhatsApp → Configuration → Webhook*. Set the callback URL to `https://your-domain/webhook`, enter your verify token, and subscribe to the **messages** field.

---

## 🔌 Endpoints & Commands

| Route | Purpose |
|---|---|
| `GET /` | Health check |
| `GET` / `POST /webhook` | Meta verification / incoming messages |
| `GET /privacy` · `/terms` · `/data-deletion` | Compliance pages |

| Admin command | Effect |
|---|---|
| `#pause` | Stops automatic replies for everyone |
| `#resume` | Turns them back on |

---

## 🛠️ Set Up a New Business

1. Copy `business/manishai.js` to `business/yourclient.js`.
2. Edit identity, language, `about` and `services`, scenarios, example replies, memory (`maxMessages`, `ttlHours`), reply delay and legal-page details.
3. Set `BUSINESS=yourclient` and restart.

Reply delay = `baseMs + length × perCharMs`, capped at `maxMs`, ± `jitterMs`.

---

## ⚠️ Limitations

- **In-RAM state:** chat history and paused state reset on restart
- **Text only:** images and voice notes are ignored
- **No signature check yet:** `X-Hub-Signature-256` is not verified
- **Single process:** memory isn't shared across instances

## 🗺️ Roadmap

- [ ] Persistent storage for chat history
- [ ] Webhook signature verification
- [ ] Human handoff
- [ ] Voice note and image support
- [ ] Lead capture, bookings and follow-ups

---

<div align="center">

Built by **Manish Kumar** · [manishai.xyz](https://manishai.xyz) · [Portfolio](https://devmanishhh.vercel.app/) · [GitHub](https://github.com/ManishMandrai)

</div>
