
# AI-SupportPilot

> AI-powered IT Helpdesk & Ticket Management System  
> React Frontend · Spring Boot 3 (Java 17) · FastAPI (Python) · PostgreSQL

---

## Architecture

```
┌─────────────────────────┐         ┌──────────────────────────┐
│   React + Vite          │         │   Spring Boot 3 API      │
│   (Port 5173 dev)       │──HTTP──▶│   (Port 5000)            │
│   Tailwind + Recharts   │         │   JWT Auth · PostgreSQL  │
└─────────────────────────┘         └────────────┬─────────────┘
                                                  │ REST
                                     ┌────────────▼─────────────┐
                                     │   FastAPI AI Service     │
                                     │   (Port 8000)            │
                                     │   scikit-learn ML model  │
                                     │   Priority Classifier    │
                                     └──────────────────────────┘
                                                  │
                                     ┌────────────▼─────────────┐
                                     │   PostgreSQL 16          │
                                     │   (Port 5432)            │
                                     └──────────────────────────┘
```

---

## Quick Start (Docker Compose — Recommended)

```bash
# 1. Clone / extract the project
cd AI-SUPPORTPILOT

# 2. Copy env file
cp .env.example .env

# 3. Start everything (PostgreSQL + Python AI + Java API)
cd backend
docker compose up --build

# 4. Start the frontend (separate terminal)
npm install
npm run dev
```

Frontend → http://localhost:5173  
Java API → http://localhost:5000  
Python AI → http://localhost:8000

## Email integration (real SMTP)

When the Java API is running with SMTP configured, **Send email reply** on a support ticket
delivers a real message to the customer's inbox. The dashboard UI stays the same.

1. Copy `.env.example` to `.env` and set:

```env
MAIL_ENABLED=true
SMTP_HOST=smtp.gmail.com          # or your provider
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-app-password   # Gmail: use an App Password
SMTP_FROM=your-email@gmail.com
VITE_API_URL=http://localhost:5050/api
```

2. Start PostgreSQL + Java API, then the frontend (`npm run dev`).
3. Create a ticket from **Email Inbox** (paste a customer email), open **Resolve ticket**, write
   a reply, and click **Send email reply**.

Optional: set matching `EMAIL_API_KEY` and `VITE_EMAIL_API_KEY` to protect the send endpoint.

If the backend is unreachable, replies are still saved in **demo mode** on the ticket timeline.

## Demo email and AI workflows

The frontend also works standalone with localStorage when the backend is not running:

- Support agents can open **Email Inbox** and paste an incoming customer email to create a
  ticket with the sender, subject, message, priority classification, and linked timeline.
- On a support ticket, **Generate AI Reply** uses the existing knowledge base to create an
  editable draft. The agent must review and approve it before sending.
- The floating customer assistant answers common password, refund, access, and knowledge
  base questions. When it is not confident, it directs the customer to create a ticket.

---

## Running Services Individually

### PostgreSQL
```bash
docker run --name supportpilot-db \
  -e POSTGRES_DB=supportpilot \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 -d postgres:16-alpine
```

### Python AI Service
```bash
cd backend/python-api
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```
