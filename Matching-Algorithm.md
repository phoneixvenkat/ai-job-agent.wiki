---

### Page 4 — Matching Algorithm

Click **New Page** → Title: `Matching Algorithm`

```markdown
# 🧠 Matching Algorithm

## Overview

JobPilot AI uses a hybrid matching system combining TF-IDF (traditional NLP) with Groq LLM (large language model) intelligence.

## Algorithm 1 — TF-IDF Fit Scorer

### What It Does
Converts both resume and job description into TF-IDF vectors and measures cosine similarity.

### How It Works
```python
vectorizer = TfidfVectorizer(stop_words="english", max_features=500)
matrix = vectorizer.fit_transform([resume_text, job_description])
fit_score = cosine_similarity(matrix[0:1], matrix[1:2])[0][0] * 100

Strengths
Fast — processes 20 jobs in under 2 seconds
No internet required
Consistent and reproducible
Limitations
Cannot understand context or synonyms
Penalizes different wording for same skill
Algorithm 2 — Groq LLM Matcher
What It Does
Sends resume + job description to Groq Llama 3.1 and gets an intelligent assessment.
How It Works:
prompt = f"""Analyze how well this candidate matches the job.
Return JSON with: llm_score, recommendation, match_reason, missing_skills"""

response = llm.invoke([HumanMessage(content=prompt)])
result = json.loads(response.content)
Output Format:
{
    "llm_score": 85,
    "recommendation": "APPLY",
    "match_reason": "Strong Python and ML skills match core requirements",
    "missing_skills": ["Docker", "MLflow"],
    "strong_matches": ["Python", "NLP", "LangChain"]
}
Strengths
Understands context and synonyms
Provides human-readable explanations
Identifies hidden requirements
Combined Score:combined = (fit_score × 0.4) + (llm_score × 0.6)
LLM gets 60% weight because it understands context better.
Recommendation Engine
Score
Recommendation
Action
≥ 70%
APPLY
Strong match — apply immediately
40-69%
CONSIDER
Review carefully before applying
< 40%
SKIP
Significant skill gaps

Duplicate Detection — 2 Agents
Agent 1 — In-Memory (MD5):
key = f"{normalize(title)}{normalize(org)}"
hash = hashlib.md5(key.encode()).hexdigest()
# If hash already seen → duplicate

Agent 2 — Database Check
SELECT COUNT(*) FROM applications
WHERE LOWER(title) = %s AND LOWER(org) = %s
# If count > 0 → already applied

Adaptive Pattern Learning
After every application outcome:
save_adaptive_pattern("job_title", title, success=True/False)
save_adaptive_pattern("company", org, success=True/False)
save_adaptive_pattern("source", source, success=True/False)

After 3+ data points, system generates recommendations like:
"Apply more on Greenhouse — highest response rate"
"Focus on ML Engineer roles — best match for your profile"






