# Job-Finding_Ai_Agent


Automated agent that searches for Agentic AI 
jobs daily and delivers matches to email.

## What It Does

- Searches JSearch API for Agentic AI roles
- Scores each job using OpenAI GPT
- Filters C2C remote positions only
- Sends one daily email with all matches

## Tech Stack

- N8N — workflow automation
- JSearch API — job data from LinkedIn/Indeed
- OpenAI GPT — job scoring and matching
- Gmail — email delivery

## How It Wor

Schedule (9am daily)
↓
JSearch API (3 queries)
↓
Merge Results
↓
Extract Job Data
↓
AI Scoring (OpenAI)
↓
Filter APPLY + C2C
↓
Format Email
↓
Gmail Delivery

## Setup

1. Import workflow JSON into N8N
2. Add your OpenAI API key
3. Add your JSearch RapidAPI key
4. Connect Gmail account
5. Activate workflow

## Sample Output

Today's Agentic AI Job Matches
Job 1
Title:    Agentic AI Engineer
Company:  Ahura Workforce Solutions
Score:    9/10
C2C:      YES
Link:     https://...[Job_Finder_Agent.json](https://github.com/user-attachments/files/28288013/Job_Finder_Agent.json)

