# ReviveAI – Intelligent Repair, Reuse & Recovery Platform

**"Don't replace it. Understand it. Revive it."**

ReviveAI is a full-stack web application that helps users decide whether a broken or unwanted product should be repaired, reused, donated for parts, recycled, or safely disposed of — reducing waste and saving money through AI-powered analysis.

## Features

- **AI Product Analysis** — Upload a photo, describe the problem, and get a repairability score (0-100), cost estimates, repair vs replace recommendation, reusable parts, recycling guidance, and environmental impact.
- **Community Parts Exchange** — List and find reusable components from damaged products with an AI compatibility matcher.
- **Repair Knowledge Assistant** — AI chatbot that answers repair, maintenance, and recycling questions (safety-first: refuses hazardous step-by-step instructions).
- **Impact Dashboard** — Track your environmental contribution with charts for waste prevented, CO₂ saved, water saved, and money saved.
- **Admin Dashboard** — Manage users, review reports, moderate listings, manage knowledge articles, and monitor AI prediction confidence.
- **Authentication** — Email/password auth with 4 account types: User, Repair Expert, Recycler, Administrator.

## Supported Categories

Electronics, Home Appliances, Furniture, Bicycles, Tools, Audio & Video, Gaming, and Other.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Backend/Database | Supabase (PostgreSQL + Auth + Storage) |
| Charts | Custom SVG components (no external chart library) |
| AI Engine | Client-side placeholder logic (see below) |

## AI Architecture (7 Modules)

The platform is built around 7 AI modules. Currently, these run as client-side placeholder logic in `src/lib/aiEngine.ts`. To connect trained models:

1. **Image Classification Model** — Identifies product category from photos. Replace `runAnalysis()` image classification with a call to a PyTorch/TensorFlow model or FastAPI endpoint.
2. **Visual Damage Detection Model** — Detects cracks, corrosion, broken parts. Replace the `detectDamage()` function.
3. **NLP Symptom Analysis Model** — Understands problem descriptions. Replace the `inferProbableFault()` function.
4. **Repairability Scoring Engine** — Calculates 0-100 score from age, damage, cost, safety. Replace the scoring logic in `runAnalysis()`.
5. **Recommendation Engine** — Classifies best action (Repair/Reuse/Donate/Recycle/Dispose). Replace the recommendation logic.
6. **Parts Compatibility Matching Engine** — Matches reusable parts. Replace `matchParts()`.
7. **Environmental Impact Estimation Engine** — Estimates waste/CO₂/water/energy saved. Replace the environmental calculations.

### Connecting Real AI Models

To replace placeholder logic with trained models:

1. Deploy a FastAPI backend (Python) with endpoints for each AI module.
2. Set the API URL in your environment variables.
3. Replace the functions in `src/lib/aiEngine.ts` with `fetch()` calls to your API.
4. For image classification, send the uploaded image as a multipart form to your model endpoint.

Example replacement in `aiEngine.ts`:

```typescript
export async function runAnalysis(input: AnalysisInput): Promise<AnalysisResult> {
  const response = await fetch(`${import.meta.env.VITE_AI_API_URL}/analyze`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  });
  if (!response.ok) throw new Error('AI analysis failed');
  return response.json();
}
```

## Database Schema

All tables use Supabase with Row Level Security (RLS):

| Table | Purpose |
|-------|---------|
| `profiles` | Extends `auth.users` with full_name and account_type |
| `categories` | Supported product categories (reference data) |
| `analyses` | AI analysis records with inputs and results |
| `parts` | Community parts exchange listings |
| `part_requests` | Requests for listed parts |
| `articles` | Repair knowledge base articles |
| `feedback` | User feedback on AI predictions |
| `chat_messages` | Repair assistant conversation history |

### RLS Policies

- **Owner-scoped tables** (profiles, analyses, parts, feedback, chat_messages): users can only CRUD their own data.
- **Public read tables** (categories, articles, parts): all authenticated users can read; admin-only writes.
- **Part requests**: readable by both requester and part owner.
- **Storage**: users can upload to their own folder; public read for images.

## Getting Started

### Prerequisites

- Node.js 18+
- A Supabase project (already provisioned in this environment)

### Installation

```bash
npm install
npm run dev
```

### Environment Variables

The following are pre-configured in `.env`:

```
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

To connect real AI models, add:

```
VITE_AI_API_URL=http://localhost:8000
```

### Build

```bash
npm run build
```

## Project Structure

```
src/
├── components/
│   ├── Layout.tsx          # Navbar, Footer, Logo
│   └── ui.tsx              # ScoreRing, ProgressBar, BarChart, DonutChart, AnalysisLoader, Toast, EmptyState
├── lib/
│   ├── aiEngine.ts          # AI analysis + parts matching + chatbot logic (placeholder)
│   ├── auth.tsx             # Auth context with Supabase
│   ├── router.tsx           # Hash-based router
│   └── supabase.ts          # Supabase client + TypeScript types
├── pages/
│   ├── LandingPage.tsx      # Hero, how-it-works, impact stats, categories, AI modules
│   ├── AuthPage.tsx         # Login & Registration with account types
│   ├── AnalyzePage.tsx      # Drag-drop upload + analysis form
│   ├── ResultPage.tsx       # Analysis results with cards, charts, actions
│   ├── DashboardPage.tsx    # User dashboard with stats and charts
│   ├── PartsPage.tsx        # Community parts exchange + AI matcher
│   ├── AssistantPage.tsx    # Repair knowledge chatbot
│   ├── ImpactPage.tsx       # Impact dashboard with charts
│   └── AdminPage.tsx        # Admin management dashboard
├── App.tsx                  # Main app with routing
├── main.tsx                 # Entry point
└── index.css                # Tailwind + custom styles
```

## API Endpoints (Future FastAPI Backend)

When ready to connect a Python backend, here are the recommended endpoints:

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/analyze` | Run full AI analysis on product image + inputs |
| POST | `/classify` | Image classification only |
| POST | `/detect-damage` | Visual damage detection only |
| POST | `/analyze-symptoms` | NLP symptom analysis |
| POST | `/score-repairability` | Calculate repairability score |
| POST | `/recommend` | Generate recommendation |
| POST | `/match-parts` | Parts compatibility matching |
| POST | `/estimate-impact` | Environmental impact estimation |
| POST | `/chat` | Repair knowledge assistant |

## Safety Notice

AI results are preliminary guidance only. Electrical, battery-related, gas-powered, or otherwise hazardous repairs should be handled by qualified professionals. The Repair Knowledge Assistant refuses to provide step-by-step instructions for hazardous repairs and recommends professional assistance.

## License

Built for educational and demonstration purposes. © 2026 ReviveAI.
