# EnerGym — RAG Customer Chatbot (Telegram)
> A retrieval-augmented Telegram assistant that answers gym members' questions *from the club's own documents*, takes bookings and applications, and escalates tricky cases to a manager.
Platform: n8n · Stack: OpenAI (embeddings + chat), MongoDB Atlas Vector Store + chat memory, Telegram, RAG
---
Problem
Clubs answer the same questions — prices, schedule, pool, rules — over and over, and after hours nobody replies. Generic chatbots make up answers (wrong prices), which is worse than no bot.
What it does
Load flow: upload the club's PDFs/CSVs → OpenAI embeddings → MongoDB Atlas vector store (the knowledge base).
Chat flow: a Telegram message goes to an AI agent that retrieves from the vector store and answers only from it — if the answer isn't in the knowledge base, it says so and escalates instead of guessing.
Remembers context per user (MongoDB chat memory).
Collects bookings/applications one field at a time (name → phone → type → date), validates the phone and converts relative dates ("tomorrow" → DD.MM.YYYY).
Escalates complaints, refund requests or "talk to a human" with an `[ESCALATION]` tag.
Why it's interesting
Grounded answers — no hallucinated prices or hours.
RAG end-to-end (ingestion + retrieval) with a real vector DB.
Persistent memory and a clean escalation path.
Result
24/7 first-line support that only answers from verified club information, and hands off anything sensitive to a human.
### Screenshots
![Workflow in n8n](workflow.png)
![Telegram bot reply](telegram.png)
