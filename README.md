# 🚀 Daily LeetCode Automation with n8n

Automatically fetches **1 Easy**, **1 Medium**, and **1 Hard** LeetCode problem every day, avoids duplicates using Google Sheets, stores the selected problems, and emails the daily challenge.

---

## ✨ Features

- ✅ Runs automatically every day using n8n Schedule Trigger
- ✅ Fetches LeetCode problems from the Alfa LeetCode API
- ✅ Selects one random Easy, Medium, and Hard problem
- ✅ Prevents previously selected problems from repeating
- ✅ Stores history in Google Sheets
- ✅ Sends a formatted email containing the daily problems
- ✅ Fully no-code/low-code using n8n

---

## 🛠️ Tech Stack

- n8n
- Google Sheets
- Gmail (or SMTP)
- Alfa LeetCode API

---

## Workflow

![Workflow](screenshots/workflow.png)

---

## Google Sheet

The workflow stores every selected problem.

| Date | Difficulty | Title | Slug | Link | Topics |
|------|------------|-------|------|------|--------|

Example:

| Date | Difficulty | Title |
|------|------------|------|
| 2026-01-24 | Easy | Two Sum |

---

## Email Output

![Email](screenshots/email.png)

---

## How It Works

1. Schedule Trigger starts every day.
2. Fetches Easy, Medium, and Hard problems from the API.
3. Reads previously selected problems from Google Sheets.
4. Filters duplicate problems.
5. Randomly selects one problem from each difficulty.
6. Saves selections to Google Sheets.
7. Sends a daily email.

---

## Setup

1. Import `workflow.json` into n8n.
2. Configure:
   - Google Sheets credentials
   - Gmail/SMTP credentials
3. Create a Google Sheet with the following columns:

```
Date
Difficulty
Title
Slug
Link
Topics
```

4. Update the API URL if required.
5. Activate the workflow.

---

## API Used

Alfa LeetCode API

https://github.com/alfaarghya/alfa-leetcode-api

---

## Future Improvements

- Telegram notifications
- Discord notifications
- Weekly summary email
- Topic-based scheduling
- Difficulty balancing
- AI-generated hints

---

## License

MIT
