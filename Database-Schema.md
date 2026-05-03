''`markdown
# 🗄️ Database Schema

**Engine:** MySQL 8.0  
**Database:** jobpilot

## Tables

### 1. jobs
Stores all fetched jobs from all platforms.

| Column | Type | Description |
|---|---|---|
| id | INT PK | Auto increment |
| title | VARCHAR(256) | Job title |
| org | VARCHAR(256) | Company name |
| location | VARCHAR(256) | Job location |
| url | VARCHAR(512) | Job URL (UNIQUE) |
| source | VARCHAR(64) | Platform name |
| description | TEXT | Job description |
| fit_score | FLOAT | TF-IDF score |
| llm_score | FLOAT | LLM score |
| ats_score | FLOAT | ATS compatibility |
| salary_min | INT | Minimum salary |
| salary_max | INT | Maximum salary |
| freshness_score | INT | 1-10 freshness |
| status | VARCHAR(32) | new/applied/skipped |
| posted_at | VARCHAR(128) | Original post date |
| created_at | TIMESTAMP | When fetched |

### 2. applications
Tracks every application made.

| Column | Type | Description |
|---|---|---|
| id | INT PK | Auto increment |
| job_id | INT | Reference to jobs table |
| title | VARCHAR(256) | Job title |
| org | VARCHAR(256) | Company name |
| status | VARCHAR(32) | applied/interview/offer/rejected/skipped |
| fit_score | FLOAT | Score at time of application |
| resume_path | VARCHAR(512) | Path to generated resume |
| cover_path | VARCHAR(512) | Path to generated cover letter |
| applied_at | TIMESTAMP | When applied |
| followup_date | DATE | 7 days after applying |
| followup_done | BOOLEAN | Follow-up sent |
| score_explanation | TEXT | AI explanation |

### 3. email_intel
Stores classified email data.

| Column | Type | Description |
|---|---|---|
| id | INT PK | Auto increment |
| email_from | VARCHAR(256) | Sender address |
| email_subject | VARCHAR(512) | Subject line |
| classification | VARCHAR(64) | INTERVIEW/REJECTED/OFFER |
| sender_linkedin | VARCHAR(512) | LinkedIn URL |
| company_info | TEXT | Company details |

### 4. adaptive_patterns
Stores learning data from outcomes.

| Column | Type | Description |
|---|---|---|
| id | INT PK | Auto increment |
| pattern_type | VARCHAR(64) | job_title/company/source |
| pattern_value | VARCHAR(256) | Actual value |
| success_count | INT | Interview/offer count |
| total_count | INT | Total applications |
| success_rate | FLOAT | success/total ratio |

### 5. skill_gaps
Weekly skill gap tracking.

| Column | Type | Description |
|---|---|---|
| id | INT PK | Auto increment |
| skill_name | VARCHAR(128) | Skill name |
| frequency | INT | % of target jobs |
| user_has | BOOLEAN | User has this skill |
| progress_pct | INT | Learning progress |
| resource | VARCHAR(512) | Learning resource link |

### 6. email_log
Tracks processed emails to avoid duplicates.

| Column | Type | Description |
|---|---|---|
| id | INT PK | Auto increment |
| message_id | VARCHAR(256) UNIQUE | Email message ID |
| classification | VARCHAR(64) | Email type |
| confidence | FLOAT | Classification confidence |
