# 🏗️ System Architecture

## Overview

JobPilot AI follows a layered architecture with 7 distinct layers:
User Layer → Frontend Layer → API Layer → Orchestration Layer → Agent Layer → Intelligence Layer → Data Layer
## Architecture Diagram

View the interactive architecture diagram: [architecture.html](https://phoneixvenkat.github.io/ai-job-agent/architecture.html)

## Layer Details

### 1. User Layer
- User uploads resume (PDF/DOCX)
- Selects target roles and location
- Reviews AI-generated applications
- Clicks YES/NO to submit or skip

### 2. Frontend Layer (React + TypeScript)
- **Port:** localhost:3000
- **Pages:** Dashboard, Resume, Job Hunt, Review, Applications, Analytics, Skill Roadmap, Settings
- **UI:** Dark theme with animated particle background, glassmorphism cards
- **State:** Axios for API calls, localStorage for selected jobs

### 3. API Layer (FastAPI)
- **Port:** localhost:8000
- **Endpoints:** 18 REST endpoints
- **Auth:** None (local-only application)
- **CORS:** Configured for localhost:3000

### 4. Orchestration Layer (LangGraph)
- **StateGraph** coordinates all agents
- **Conditional routing** — LLM matching only when user enables it
- **Error handling** — each node catches exceptions independently
- **Flow:** Scout → Duplicate → Analyst → LLM Match (optional) → Score → END

### 5. Agent Layer (6 Agents)

| Agent | File | Purpose |
|---|---|---|
| Scout | `agents/scout_agent.py` | Fetch jobs from 5 platforms |
| Duplicate | `agents/duplicate_agent.py` | 2 sub-agents for deduplication |
| Analyst | `agents/analyst_agent.py` | TF-IDF scoring + ATS check |
| Writer | `agents/writer_agent.py` | Groq LLM resume + cover letter |
| Tracker | `agents/tracker_agent.py` | MySQL logging + Excel reports |
| Email | `agents/email_agent.py` | Gmail scan + classification |

### 6. Intelligence Layer

| Module | File | Purpose |
|---|---|---|
| App Scorer | `intelligence/app_scorer.py` | Combined score + explanation |
| Adaptive Pattern | `intelligence/adaptive_pattern.py` | Learn from outcomes |

### 7. Data Layer

| Technology | Purpose |
|---|---|
| MySQL 8.0 | 6 tables — jobs, applications, email_log, email_intel, adaptive_patterns, skill_gaps |
| YAML files | Resume data + bullet bank |
| .env | API keys + database credentials |

## Data Flow
User uploads resume → text extracted → cached to disk
User searches jobs → Scout fetches from 5 platforms
Duplicate Agent 1 removes in-memory duplicates (MD5 hash)
Duplicate Agent 2 checks MySQL for already-applied jobs
Analyst scores each job using TF-IDF cosine similarity
Optional: Groq LLM provides intelligent matching
Jobs displayed in React dashboard with scores
User selects jobs → Writer Agent generates resume + cover letter
User reviews → YES logs to MySQL, NO marks as skipped
Tracker generates Excel report + sets follow-up dates
Email Agent scans inbox for interview/rejection emails
Adaptive Pattern system learns from every outcome
