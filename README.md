# lumos.health

🏆 Best use of Dedalus Containers 
🏆 Best use of Sonar - Runner ups

AI-powered early detection and surveillance for **Noma** (cancrum oris) — a gangrenous infection that destroys children's faces within 72 hours. Built for community health workers in sub-Saharan Africa at HackPrinceton 2026.

Noma kills **90% of children** without treatment but costs **$1 to cure** if caught at Stage 1. 140,000 new cases annually go almost entirely undetected until it's too late.

---

## What It Does

A community health worker (CHW) photographs a child's mouth and uploads it through a simple web interface. Within seconds:

1. **AI vision analysis** — Claude identifies the WHO stage (1–5), risk score, and clinical findings from the image
2. **Clinical reasoning** — A second AI agent combines image data with patient metadata (age, symptoms, nutrition) to confirm triage priority
3. **Referral generation** — A third agent queries the nearest noma-capable clinic and produces a localized referral note in the CHW's language (Hausa, French, or English)
4. **Outbreak surveillance** — A persistent background agent polls all cases every 5 minutes. If 3+ confirmed cases appear within a 10 km radius, it fires alerts via WhatsApp and iMessage automatically

---

## Tech Stack

**Frontend**
- Vanilla HTML/CSS/JavaScript
- Leaflet.js — case map with marker clustering
- Three.js — 3D mouth visualization showing damage severity
- Firebase Auth — phone-based OTP login

**Backend**
- Node.js + Express (TypeScript)
- Supabase (PostgreSQL)
- Dedalus Labs DCS — ephemeral VM orchestration for the AI agent pipeline
- Claude Haiku — vision and reasoning inference
- Firebase Admin SDK — ID token verification
- Meta WhatsApp Cloud API + Photon Spectrum — outbreak alerting

---

## Architecture

Each screening spawns **3 ephemeral VMs** that run Python agents sequentially, then destroy themselves:

```
Photo upload
    │
    ▼
VM 1 — Vision Agent       (Claude Haiku: image → WHO stage, risk score)
    │
    ▼
VM 2 — Clinical Agent     (Claude Haiku: image data + patient metadata → triage decision)
    │
    ▼
VM 3 — Referral Agent     (nearest clinic lookup + multilingual referral note)
    │
    ▼
Case saved to Supabase

VM 4 — Surveillance Agent (persistent, polls DB every 5 min, fires cluster alerts)
```

---

## Setup

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com) project
- A [Firebase](https://firebase.google.com) project with Phone Auth enabled
- A [Dedalus Labs](https://dedaluslabs.ai) API key

### Backend

```bash
cd backend
npm install
cp .env.example .env   # fill in values below
npm run dev            # starts on localhost:3001
```

**Backend environment variables** (create `backend/.env`):

| Variable | Required | Description |
|---|---|---|
| `FIREBASE_PROJECT_ID` | Yes | Firebase project ID |
| `FIREBASE_CLIENT_EMAIL` | Yes | Firebase service account email |
| `FIREBASE_PRIVATE_KEY` | Yes | Firebase service account private key |
| `DEDALUS_API_KEY` | Yes | Dedalus Labs API key |
| `SUPABASE_URL` | Yes | Supabase project URL |
| `SUPABASE_KEY` | Yes | Supabase service role key |
| `PORT` | No | Server port (default: 3001) |
| `FRONTEND_URL` | No | CORS origin (default: `*`) |
| `MOCK_MODE` | No | Set `true` to skip VMs and return demo responses |
| `WHATSAPP_PHONE_NUMBER_ID` | No | Meta WhatsApp phone number ID |
| `WHATSAPP_ACCESS_TOKEN` | No | Meta WhatsApp access token |
| `WHATSAPP_ALERT_TO_NUMBER` | No | Phone number to receive outbreak alerts |
| `ORCHESTRATOR_URL` | No | iMessage notification endpoint |
| `ORCHESTRATOR_INTERNAL_SECRET` | No | iMessage endpoint auth secret |

### Database

Run the migrations in your Supabase SQL editor:

```bash
backend/supabase/migrations/001_initial_schema.sql
backend/supabase/migrations/002_auth_phone.sql
```

Seed clinic data into the `clinics` table with `noma_capable = true`.

### Frontend

1. Create `frontend/firebase-config.js`:

```javascript
window.FIREBASE_CONFIG = {
  apiKey: 'YOUR_FIREBASE_API_KEY',
  authDomain: 'your-project.firebaseapp.com',
  projectId: 'YOUR_PROJECT_ID',
};
```

2. Serve `frontend/index.html` via any static server:

```bash
cd frontend
python -m http.server 5173
```

Point it at your backend by setting `VITE_API_URL` or updating the API base URL in the frontend config.

---

## API Routes

| Method | Route | Auth | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Firebase token | Register or log in a user |
| `POST` | `/cases` | Bearer token | Submit a new case with image |
| `GET` | `/cases` | Bearer token | List cases (paginated, filtered) |
| `GET` | `/cases/public` | None | Public case feed for map view |
| `GET` | `/clinics` | Bearer token | List noma-capable clinics |
| `GET` | `/alerts` | Bearer token | List outbreak alerts |
| `GET` | `/health` | None | Health check |

---

## Development Notes

- Set `MOCK_MODE=true` to develop without Dedalus VMs — returns a realistic demo diagnosis response
- The surveillance agent (`backend/src/lib/surveillance.ts`) runs as a persistent background VM; in production it should be started once on server boot
- Claude Haiku was chosen over Sonnet/Opus to balance latency and cost in low-connectivity environments
- All triage decisions err on the side of caution — ambiguous cases are flagged as urgent

---

## Built at HackPrinceton 2026
