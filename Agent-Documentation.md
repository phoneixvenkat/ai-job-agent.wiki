---

### Page 5 — Agent Documentation

Click **New Page** → Title: `Agent Documentation`

```markdown
# 🤖 Agent Documentation

## Agent Overview

JobPilot AI uses 6 specialized AI agents coordinated by a LangGraph StateGraph orchestrator.

## 1. Scout Agent (`agents/scout_agent.py`)

**Purpose:** Discover jobs from multiple platforms

**Sources:**
| Platform | Method | Jobs |
|---|---|---|
| Greenhouse | REST API | 300+ |
| Lever | REST API | 240+ |
| LinkedIn | HTML Scraping | 45 |
| Remotive | REST API | 15 |
| Indeed | RSS Feed | Blocked by network |

**Key Functions:**
- `run_scout(config, roles, location)` — main entry point
- `deduplicate(jobs)` — MD5 hash deduplication
- `match_job(job, required, exclude)` — regex filtering
- `score_freshness(job)` — posted date scoring (1-10)

**Output:** List of unique, filtered jobs sorted by freshness

---

## 2. Duplicate Agent (`agents/duplicate_agent.py`)

**Purpose:** Remove duplicate jobs using 2 sub-agents

**Agent 1 — In-Memory:**
- Normalizes title + company name
- Creates MD5 hash
- Tracks seen hashes in set
- O(1) lookup per job

**Agent 2 — Database:**
- Queries MySQL applications table
- Checks if title + org already exists
- Prevents re-applying to same job

**Output:** Clean job list + duplicate report

---

## 3. Analyst Agent (`agents/analyst_agent.py`)

**Purpose:** Score and analyze every job

**Scoring Methods:**
- TF-IDF cosine similarity (fit_score)
- Keyword extraction (missing_skills)
- ATS compatibility check (ats_score)
- Salary estimation (salary_map lookup)

**Key Functions:**
- `calculate_fit_score(resume, jd)` — TF-IDF scoring
- `get_missing_skills(resume, jd)` — skill gap detection
- `calculate_ats_score(resume, jd)` — keyword density
- `estimate_salary(title, location)` — salary lookup
- `decode_jd(title, jd)` — LLM JD translation

---

## 4. Writer Agent (`agents/writer_agent.py`)

**Purpose:** Generate tailored resume and cover letter

**Uses:** Groq Llama 3.1 via LangChain

**Process:**
1. Load base resume from YAML
2. Load bullet bank from YAML
3. Pick best matching projects using tag scoring
4. Rewrite summary with LLM for specific job
5. Generate cover letter with LLM
6. Save as .docx files

**Key Functions:**
- `rewrite_summary_llm(summary, title, jd)` — LLM summary
- `generate_cover_letter_llm(base, job, jd)` — LLM cover letter
- `build_resume_doc(...)` — python-docx builder
- `run_writer(job, resume_text, use_llm)` — main entry

---

## 5. Tracker Agent (`agents/tracker_agent.py`)

**Purpose:** Log everything and generate reports

**Features:**
- MySQL application logging
- CSV backup logging
- Excel report generation (openpyxl)
- Follow-up date calculation (7 days)
- Status tracking (applied/interview/offer/rejected/skipped)

---

## 6. Email Agent (`agents/email_agent.py`)

**Purpose:** Scan inbox for job-related emails

**Process:**
1. Connect to Gmail/Outlook via IMAP
2. Fetch recent emails
3. LLM classifies each email
4. Categories: INTERVIEW_INVITED, REJECTED, OFFER_RECEIVED, MORE_INFO_NEEDED
5. Find sender LinkedIn profile
6. Get company information via LLM
7. Save to email_intel MySQL table

---

## Orchestrator (`agents/orchestrator.py`)

**Technology:** LangGraph StateGraph

**Flow:**scout_node → duplicate_node → analyst_node → [conditional] → score_node → END
↓
llm_match_node (if use_llm=True)
**State:** JobPilotState TypedDict with all job lists, config, errors, and status

