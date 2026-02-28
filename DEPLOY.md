# PathPilot — Deployment Guide

## Architecture

```
Vercel (Next.js frontend)  ←→  Render (FastAPI backend)  ←→  Supabase (optional DB)
```

---

## 1. Prerequisites

- GitHub account with your PathPilot repo pushed
- [Anthropic API key](https://console.anthropic.com/) ← powers the AI roadmaps
- (Optional) [Supabase](https://supabase.com) account for saving roadmaps

---

## 2. Deploy Backend → Render

1. Go to [render.com](https://render.com) → **New → Web Service**
2. Connect your GitHub repo
3. Configure the service:
   - **Root Directory:** `backend`
   - **Runtime:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

4. Under **Environment Variables**, add:
   ```
   ANTHROPIC_API_KEY=sk-ant-your-key-here
   ALLOWED_ORIGINS=https://your-app.vercel.app
   ```
   And optionally:
   ```
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_SERVICE_KEY=your-service-role-key
   ```

5. Click **Deploy**. Note your Render URL (e.g. `https://pathpilot-api.onrender.com`)

> **Free tier note:** Render spins down free services after inactivity. The first request after sleep takes ~30s. Upgrade to a paid plan for always-on.

---

## 3. Deploy Frontend → Vercel

1. Go to [vercel.com](https://vercel.com) → **New Project**
2. Import your GitHub repository
3. Configure:
   - **Framework Preset:** Next.js
   - **Root Directory:** `frontend`
4. Under **Environment Variables**, add:
   ```
   NEXT_PUBLIC_API_URL=https://pathpilot-api.onrender.com
   ```
5. Click **Deploy**

---

## 4. Post-Deployment

After Vercel gives you your domain (e.g. `https://pathpilot.vercel.app`):

1. Go back to Render → your service → **Environment**
2. Update `ALLOWED_ORIGINS` to your real Vercel URL:
   ```
   ALLOWED_ORIGINS=https://pathpilot.vercel.app
   ```
3. Redeploy the backend (or it takes effect on next restart)

---

## 5. Optional: Set Up Supabase DB

1. Create a project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** and run `backend/supabase_schema.sql`
3. Go to **Settings → API** and copy:
   - **Project URL** → `SUPABASE_URL`
   - **service_role key** → `SUPABASE_SERVICE_KEY`
4. Add both to your Render environment variables

---

## 6. Local Development

**Backend:**
```bash
cd backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # fill in ANTHROPIC_API_KEY
uvicorn app.main:app --reload --port 8000
```

**Frontend:**
```bash
cd frontend
npm install
# .env.local already set to http://localhost:8000
npm run dev
```

Open http://localhost:3000

---

## Bugs Fixed in This Version

| Bug | Fix |
|-----|-----|
| Frontend called `/generate-strategy` (wrong path) | Updated to `/api/generate-strategy` |
| Frontend sent `{skills, timeline: "4 months"}` but backend expected `{resume_text, timeline_months: 4}` | Added `parseTimelineMonths()` and mapped field names in `api.ts` |
| No AI integration — roadmaps were purely rule-based | Added Anthropic Claude integration with rule-based fallback |
| `ANTHROPIC_API_KEY` not in config | Added to `Settings` in `config.py` |
