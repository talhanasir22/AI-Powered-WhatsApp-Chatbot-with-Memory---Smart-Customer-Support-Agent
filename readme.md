# 💬 AI-Powered WhatsApp Chatbot with Memory – Smart Customer Support Agent (n8n + Supabase + Postgres)

An AI-driven WhatsApp chatbot built entirely with **official n8n nodes** — no custom HTTP requests required.
It retrieves relevant document chunks from **Supabase**, generates accurate responses using **GPT (OpenAI or Claude)**, and stores all interactions in **Postgres** for long-term memory and analytics.

---

## 🔧 Tech Stack

* **WhatsApp** — message trigger and response delivery
* **Supabase** — vector similarity search via Select node
* **OpenAI / Claude** — natural language response generation
* **Postgres** — persistent conversation logging
* **Google Drive** — document ingestion and chunk management

---

## 🧠 Workflow Overview

1. **WhatsApp Trigger** captures incoming user messages
2. **Supabase Select Node** performs vector search for relevant chunks
3. **OpenAI Node** or **Claude Node** composes a concise, context-aware reply
4. **WhatsApp Reply Node** sends the generated answer back to the user
5. **Postgres Insert Node** logs the full interaction (question + answer)
6. *(Optional)* **Google Drive Integration** uploads and processes new files into Supabase

---

## 🗃️ Postgres Schema

```sql
CREATE TABLE conversation_log (
  id SERIAL PRIMARY KEY,
  phone TEXT,
  question TEXT,
  answer TEXT,
  timestamp TIMESTAMPTZ DEFAULT NOW()
);
