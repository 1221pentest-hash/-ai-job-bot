# 🤖 AI Job Search Automation Pipeline

> A fully automated job search system built with n8n that searches multiple Canadian job boards daily, scores results with AI, logs everything to Google Sheets, and delivers alerts via Gmail and Telegram — hands-free.

---

## 📌 Project Overview

Built out of a real need: manually searching 4 job boards every day was slow and inefficient. This pipeline automates the entire process — from search to notification — and demonstrates practical skills in API integration, workflow automation, and data processing directly applicable to IT and security operations roles.

**Status:** 🟢 Live & running daily

---

## 🚀 Features

- **Multi-source job search** — queries 4 Canadian job boards simultaneously
  - Adzuna Canada (Montréal & Ottawa)
  - Job Bank Canada (Government portal)
  - Remotive
  - Arbeitnow
- **AI-powered scoring** — ranks each job 1–10 based on skill match relevance
- **Duplicate prevention** — tracks seen jobs so you never get the same result twice
- **Google Sheets logging** — automatic tracker with title, company, location, score, URL
- **Gmail daily digest** — one consolidated email with all new matching jobs
- **Telegram instant alerts** — real-time mobile notifications for top-scored jobs
- **Scheduled execution** — runs automatically every morning, no manual trigger needed

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Workflow engine | n8n |
| Job sources | Adzuna API, Job Bank Canada API, Remotive API, Arbeitnow API |
| Logging | Google Sheets API |
| Notifications | Gmail API + Telegram Bot API |
| Scripting | JavaScript (n8n Function nodes) |

---

## 📊 How It Works

```
⏰ Schedule Trigger (daily)
        ↓
🔍 4 Job Sources queried simultaneously
        ↓
🔄 Results merged & normalized
        ↓
🤖 AI scoring — relevance ranked 1–10
        ↓
🔎 Duplicates filtered out
        ↓
📊 Logged to Google Sheets
        ↓
📧 Gmail digest sent + 📱 Telegram alert fired
```

---

## ⚙️ Setup

1. Install n8n: `npx n8n` or use [n8n.cloud](https://n8n.io)
2. Import the workflow `.json` file from this repo
3. Configure credentials in n8n:
   - Adzuna App ID & API Key
   - Google Sheets OAuth2
   - Gmail OAuth2
   - Telegram Bot Token & Chat ID
4. Set your target job titles and locations in the Search nodes
5. Activate the workflow — it runs on schedule automatically

---

## 📈 Results

- Searches 100+ job postings daily across 4 platforms
- Filters and scores automatically — no manual review needed
- One daily email digest instead of 4 separate job board logins
- Instant Telegram notification for high-scoring matches

---

## 🎯 Skills Demonstrated

`n8n` `Workflow Automation` `REST API Integration` `Google Sheets API`
`Telegram Bot API` `Gmail API` `JavaScript` `Data Processing`
`Pipeline Design` `Scheduled Automation`

---

## 🗺️ Roadmap

- [ ] Add LinkedIn Jobs as a 5th source
- [ ] Slack notification channel
- [ ] Web dashboard to browse results
- [ ] Auto-draft cover letters for top matches using Claude API

---

## 👤 About

**Israel Loyo** — IT Support Technician | Aspiring Cybersecurity Analyst
📍 Montréal, QC | Open to remote & hybrid
🎓 Cybersecurity Analyst Diploma — Willis College
📜 CompTIA Security+ | CCNA In Progress

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/israelloyo)

