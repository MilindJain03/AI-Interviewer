# 🎙️ AI Interviewer

An intelligent, real-time AI Interviewer platform that evaluates candidates by scraping their GitHub profile, conducting a live audio interview using the OpenAI WebRTC Realtime API, and providing an automated score and feedback using Google Gemini. 

---

## ✨ Features

- **Real-Time Voice AI:** Conducts dynamic conversational interviews using the OpenAI GPT-Realtime API.
- **GitHub Profiling:** Scrapes the candidate's GitHub profile to contextualize the interview.
- **Automated Evaluation:** Uses Google Gemini to analyze the interview transcript, generate constructive feedback, and calculate a score.
- **Modern Tech Stack:** Built with a Turborepo monorepo, utilizing Bun, React 19, Tailwind CSS, and Express.
- **Robust Database:** Stores session data and messages in PostgreSQL using Prisma ORM.

---

## 🏗️ Tech Stack

### Frontend (`apps/frontend`)
- **Framework:** React 19 + React Router 7
- **Styling:** Tailwind CSS + Radix UI + Lucide Icons
- **Build Tool:** Bun
- **Audio/WebRTC:** Integrated with native WebRTC for the OpenAI Realtime API.

### Backend (`apps/backend`)
- **Runtime & Framework:** Node.js + Express 5
- **Database:** PostgreSQL + Prisma ORM (`@prisma/client` & `@prisma/adapter-pg`)
- **AI Integration:** 
  - `gpt-realtime` via OpenAI API for voice interaction
  - `@google/genai` (Gemini API) for final evaluation
- **Web Scraping:** Playwright + Proxies for GitHub data collection

---

## 🚀 Getting Started

### Prerequisites

- [Bun](https://bun.sh/) (v1.0+)
- Node.js (v18+)
- PostgreSQL Database
- API Keys:
  - **OpenAI API Key** (with access to Realtime models)
  - **Google Gemini API Key**
  - *(Optional)* Proxy credentials for scraping

### Installation

1. **Clone the repository and navigate into the project:**
   ```bash
   git clone <repository-url>
   cd ai-interviewer-main
   ```

2. **Install dependencies:**
   ```bash
   bun install
   ```
   *(Since this is a Turborepo, this will install dependencies for all apps and packages).*

### Environment Variables

Create a `.env` file in `apps/backend/` and add the following required keys:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/ai_interviewer"

# AI Providers
OPENAI_KEY="your-openai-api-key"
GEMINI_API_KEY="your-gemini-api-key"

# Scraper Proxies (Optional but recommended for GitHub scraping)
PROXY_URL="http://your-proxy-url"
# DATAIMPULSE_PROXY_URL=... (See backend/index2.js for more proxy config options)
```

### Database Setup

Run Prisma migrations to initialize your database schema:

```bash
cd apps/backend
npx prisma generate
npx prisma db push
```

### Running the Application

To start both the frontend and backend development servers concurrently from the root directory:

```bash
bun run dev
```

- **Frontend** will be available based on your Bun configuration (typically `http://localhost:5173` or similar).
- **Backend** runs on `http://localhost:3001`.

---

## 📂 Project Structure

```text
ai-interviewer-main/
├── apps/
│   ├── backend/       # Express server, Prisma schema, AI integration logic
│   └── frontend/      # React UI for the interview experience
├── packages/
│   ├── eslint-config/ # Shared ESLint configurations
│   ├── typescript-config/ # Shared tsconfig
│   └── ui/            # Shared UI components (if any)
├── package.json       # Root package (Turborepo config)
└── turbo.json         # Turborepo build pipeline
```
