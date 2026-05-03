# 🚀 Setup Guide

## Prerequisites

- Python 3.11+
- Node.js 18+
- MySQL 8.0
- Groq API key (free at https://console.groq.com)

## Step 1 — Clone Repository

```bash
git clone https://github.com/phoneixvenkat/ai-job-agent.git
cd ai-job-agent
Step 2 — Create Virtual Environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# Mac/Linux
source .venv/bin/activate
Step 3 — Install Python Dependencies
pip install -r requirements.txt
Step 4 — Install Frontend Dependencies
cd frontend
npm install
cd ..
Step 5 — Setup MySQL
mysql -u root -p
CREATE DATABASE jobpilot;
EXIT;
Step 6 — Create .env File
Copy .env.example to .env and fill in your values:
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.1-8b-instant
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DATABASE=jobpilot
Get free Groq API key: https://console.groq.com → API Keys → Create
Step 7 — Run Backend
python -m uvicorn backend.main:app --reload
Should show:
✅ MySQL database initialized successfully!
INFO: Application startup complete.
Step 8 — Run Frontend
Open a new terminal:
cd frontend
npm start

Step 9 — Open Application
Open browser at http://localhost:3000
Troubleshooting
Issue
Fix
ModuleNotFoundError: mysql
pip install mysql-connector-python
ModuleNotFoundError: langchain_groq
pip install langchain-groq
MySQL connection refused
Make sure MySQL service is running
Port 3000 in use
Kill process or use port 3001
GROQ API error
Check .env has valid API key