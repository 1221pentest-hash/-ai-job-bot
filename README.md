# 🤖 Automated IT Job Search Pipeline

A fully automated job search system built with n8n that searches 
multiple Canadian job boards daily and sends alerts via Gmail and Telegram.

## 🚀 Features

- **Multi-source job search** across 4 job boards simultaneously
  - Adzuna Canada (Montreal & Ottawa)
  - Remotive
  - Arbeitnow
  - Job Bank Canada
- **AI-powered scoring** — ranks jobs 1-10 based on relevance
- **Google Sheets logging** — automatic job tracker
- **Gmail digest** — daily email with all new jobs
- **Telegram alerts** — instant mobile notifications
- **Duplicate prevention** — never see the same job twice

## 🛠️ Tech Stack

- n8n (workflow automation)
- Google Sheets API
- Gmail API
- Telegram Bot API
- Adzuna Jobs API
- Remotive API
- JavaScript (Node.js)

## 📊 How It Works

Triggers (Schedule/Manual)
↓
4 Job Sources searched simultaneously
↓
Data normalized & scored
↓
Filtered for Canadian jobs
↓
Logged to Google Sheets
↓
Gmail digest + Telegram alert sent

## 🔧 Setup

1. Install n8n: `npx n8n`
2. Import the workflow JSON file
3. Add your API credentials:
   - Adzuna App ID & Key
   - Google Sheets OAuth
   - Gmail OAuth
   - Telegram Bot Token
4. Publish and run!

## 📈 Results

- Searches 4 job boards daily
- Filters and scores 100+ jobs automatically
- Sends one daily digest email
- Instant Telegram notifications

## 👤 Author

**Israel Loyo**
- CompTIA Security+ Certified
- Cisco CCNA (In Progress)
- IT Support & Help Desk Specialist
