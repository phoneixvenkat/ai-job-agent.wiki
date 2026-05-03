# ⚡ API Reference

**Base URL:** `http://localhost:8000`

## Resume

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/resume/upload` | Upload resume PDF/DOCX |

**Request:** `multipart/form-data` with `file` field  
**Response:** `{ message, filename, length, preview }`

---

## Jobs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/jobs/search` | Search jobs across all platforms |
| GET | `/api/jobs` | Get cached jobs |
| POST | `/api/jobs/apply` | Log application to MySQL |
| POST | `/api/jobs/skip` | Mark job as skipped |
| POST | `/api/jobs/dryrun` | Test search without applying |

### Search Request
```json
{
  "roles": ["Data Scientist"],
  "location": "Remote",
  "limit": 20,
  "use_llm": false
}
Search Response:
{
  "jobs": [...],
  "total": 258,
  "matched": 132,
  "duplicates_removed": 66,
  "clean_count": 20
}
Request:
{
  "job": { "title": "...", "org": "...", "description": "..." },
  "use_llm": true
}
