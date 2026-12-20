
# ☀️ Personal Morning Briefing Agent

An automated personal briefing system built with **n8n, JavaScript, and locally hosted AI**. It brings together unread emails, calendar events, personal tasks, and technology news into a consolidated Telegram briefing.

## 🚀 Features

- **Email Intelligence:** Retrieves unread Gmail messages from the last 24 hours and uses a local LLM to generate concise email highlights.
- **Daily Schedule:** Fetches today's Google Calendar events and upcoming events.
- **Task Management:** Reads tasks from Google Sheets, filters completed tasks, sorts by priority and due date, and identifies overdue and due-today tasks.
- **Tech News:** Collects Hacker News articles through RSS and ranks stories using community points.
- **Local AI Processing:** Uses Ollama with Qwen 3.5:2b to summarize email previews without relying on paid cloud AI APIs.
- **Telegram Delivery:** Combines the collected information into a consolidated morning briefing.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| JavaScript | Data processing and aggregation |
| Ollama | Local LLM inference |
| Qwen 3.5:2b | Email summarization |
| Gmail API | Email retrieval |
| Google Calendar API | Schedule retrieval |
| Google Sheets API | Task management |
| Hacker News RSS | Technology news |
| Telegram Bot API | Briefing delivery |

## 🏗️ Workflow Architecture

1. **Schedule Trigger:** Starts the workflow daily at 7:30 AM (IST).
2. **Data Collection:** Retrieves unread emails, calendar events, Hacker News articles, and Google Sheets tasks.
3. **Data Processing:** JavaScript cleans, organizes, and combines the collected information.
4. **Task Prioritization:** Identifies overdue tasks, blocked tasks, and upcoming deadlines.
5. **AI Summarization:** Sends email previews to the locally hosted Ollama model running Qwen 3.5:2b.
6. **Message Generation:** Combines email highlights, schedules, tasks, reminders, and technology news.
7. **Telegram Delivery:** Sends the generated briefing through a Telegram bot.

## ⚙️ Setup

### Prerequisites

- Self-hosted n8n Community Edition
- Ollama installed locally
- Qwen 3.5:2b model
- Google account with Gmail, Calendar, and Sheets access
- Telegram bot created using [BotFather](https://t.me/BotFather)

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/pradeep-1200/personal-morning-briefing-agent.git
   cd personal-morning-briefing-agent
   ```

2. Import `workflows/morning-briefing.json` into your n8n instance.

3. Configure the following credentials in n8n:
   - Gmail OAuth2
   - Google Calendar OAuth2
   - Google Sheets OAuth2
   - Telegram Bot API

4. Install the local AI model:

   ```bash
   ollama pull qwen3.5:2b
   ```

5. Ensure Ollama is accessible from n8n through the configured API endpoint.

6. Configure your Google Sheets task data and verify the timezone.

7. Test each integration, execute the complete workflow, and activate the schedule trigger.

## 📋 Task Sheet Format

The Google Sheet should contain the following columns:

| Task | Due Date | Priority | Status | Notes |
|---|---|---|---|---|
| Complete DSA practice | 12/21/2026 | High | Pending | Arrays |
| Revise Java | 12/22/2026 | Medium | Pending | Collections |

**Supported task information:**
- Task name
- Due date
- Priority
- Status
- Optional notes

Completed tasks are excluded from the briefing.

## 🔒 Privacy & Security

- Credentials are configured through n8n credential management.
- Never commit API keys, bot tokens, OAuth secrets, or personal identifiers.
- Only email sender information, subject lines, and preview snippets are sent to the local Ollama model.
- Secure your local Ollama service and n8n instance.
- Sanitize exported workflow JSON before publishing it publicly.

## 🔮 Future Enhancements

- Personalized technology news filtering.
- GitHub trending repository updates.
- Improved email urgency classification.
- Intelligent task recommendations.
- Execution monitoring and failure notifications.
- Historical briefing archive.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

**Built with n8n, JavaScript, and local AI.**
