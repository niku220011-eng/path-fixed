# PathPilot

AI-powered career roadmap generator for students and early-career engineers.

## Project Structure

```
pathpilot/
├── backend/                  # FastAPI Python backend
│   ├── app/
│   │   ├── main.py           # FastAPI app entry point
│   │   ├── config.py         # Pydantic settings
│   │   ├── models/
│   │   │   └── schemas.py    # Request/response models
│   │   ├── routers/
│   │   │   └── strategy.py   # POST /api/generate-strategy
│   │   └── services/
│   │       ├── roadmap_generator.py  # Core generation logic
│   │       └── database.py           # Supabase integration
│   ├── supabase_schema.sql   # Database schema
│   ├── requirements.txt
│   └── .env.example
└── frontend/                 # Next.js 14 App Router frontend
    ├── src/
    │   ├── app/
    │   │   ├── page.tsx           # Landing page
    │   │   ├── dashboard/page.tsx # Input form
    │   │   ├── roadmap/page.tsx   # Results display
    │   │   ├── layout.tsx
    │   │   └── globals.css
    │   ├── components/
    │   │   └── ui/
    │   │       ├── Navbar.tsx
    │   │       ├── Logo.tsx
    │   │       ├── Badge.tsx
    │   │       ├── Spinner.tsx
    │   │       └── ErrorMessage.tsx
    │   ├── lib/
    │   │   └── api.ts             # Typed API client
    │   └── types/
    │       └── index.ts           # TypeScript interfaces
    ├── tailwind.config.ts
    ├── package.json
    └── .env.example
```

---

## Local Development

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env           # Fill in your values
uvicorn app.main:app --reload --port 8000
```

API available at `http://localhost:8000`
Swagger docs at `http://localhost:8000/docs`

### Frontend

```bash
cd frontend
npm install
cp .env.example .env.local    # Set NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

App available at `http://localhost:3000`

---

## Database Setup (Supabase)

1. Create a project at [supabase.com](https://supabase.com)
2. Navigate to the **SQL Editor**
3. Run the contents of `backend/supabase_schema.sql`
4. Go to **Settings → API** and copy:
   - **Project URL** → `SUPABASE_URL`
   - **service_role key** → `SUPABASE_SERVICE_KEY`

> The app works without Supabase configured — roadmaps are generated but not persisted.

---

## API Reference

### POST /api/generate-strategy

**Request:**
```json
{
  "resume_text": "Python, React, basic SQL...",
  "target_role": "Backend Engineer",
  "timeline_months": 4
}
```

**Response:**
```json
{
  "id": "uuid",
  "created_at": "2024-01-01T00:00:00",
  "strategy": {
    "missing_skills": ["Docker", "PostgreSQL", "System Design"],
    "month_wise_plan": {
      "Month 1": "Foundation — ...",
      "Month 2": "Building — ..."
    },
    "projects": ["Build a scalable REST API..."],
    "interview_focus": ["Database design: normalization..."]
  }
}
```

---

## Deployment

### Backend → Render

1. Push your code to GitHub
2. Go to [render.com](https://render.com) → **New → Web Service**
3. Connect your repository and configure:
   - **Root Directory:** `backend`
   - **Runtime:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Under **Environment**, add:
   ```
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_SERVICE_KEY=your-service-role-key
   ALLOWED_ORIGINS=https://your-vercel-app.vercel.app
   ```
5. Deploy. Note your Render URL (e.g. `https://pathpilot-api.onrender.com`).

### Frontend → Vercel

1. Go to [vercel.com](https://vercel.com) → **New Project**
2. Import your GitHub repository
3. Configure:
   - **Framework Preset:** Next.js
   - **Root Directory:** `frontend`
4. Under **Environment Variables**, add:
   ```
   NEXT_PUBLIC_API_URL=https://pathpilot-api.onrender.com
   ```
5. Deploy.

### Post-deployment

After deploying both services, update the Render env var:
```
ALLOWED_ORIGINS=https://your-vercel-app.vercel.app
```

---

## Extending with an LLM

Replace the `generate_roadmap` function in `backend/app/services/roadmap_generator.py` with an OpenAI or Anthropic call:

```python
import openai

def generate_roadmap(resume_text, target_role, timeline_months):
    client = openai.OpenAI(api_key=os.environ["OPENAI_API_KEY"])
    response = client.chat.completions.create(
        model="gpt-4o",
        response_format={"type": "json_object"},
        messages=[{
            "role": "user",
            "content": f"""
Generate a career roadmap JSON for:
- Resume: {resume_text}
- Target role: {target_role}
- Timeline: {timeline_months} months

Return: {{ "missing_skills": [], "month_wise_plan": {{}}, "projects": [], "interview_focus": [] }}
"""
        }]
    )
    return RoadmapOutput(**json.loads(response.choices[0].message.content))
```
