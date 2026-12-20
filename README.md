\# Personal Morning Briefing Agent ☀️



An automated personal briefing system built with \*\*n8n, JavaScript, and locally hosted AI\*\* that consolidates unread emails, calendar events, personal tasks, and technology news into a single Telegram message every morning.



\## 🚀 Features



\- \*\*Email Intelligence:\*\* Retrieves unread Gmail messages from the last 24 hours and uses a local LLM to generate concise email highlights.

\- \*\*Daily Schedule:\*\* Fetches today's Google Calendar events and upcoming events.

\- \*\*Task Management:\*\* Reads tasks from Google Sheets, filters completed tasks, sorts by priority, and identifies overdue and due-today tasks.

\- \*\*Tech News:\*\* Collects Hacker News articles through RSS and ranks them by community points.

\- \*\*Local AI Processing:\*\* Uses Ollama with Qwen 3.5:2b to summarize email previews without relying on paid AI APIs.

\- \*\*Telegram Delivery:\*\* Combines the collected information into a consolidated morning briefing.



\## 🛠️ Tech Stack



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



\## 🏗️ Workflow Architecture



1\. \*\*Schedule Trigger:\*\* Initiates the workflow every morning at 7:30 AM (IST).

2\. \*\*Data Collection:\*\* Retrieves unread emails, calendar events, Hacker News articles, and Google Sheets tasks.

3\. \*\*Data Processing:\*\* JavaScript cleans, organizes, and combines the collected information.

4\. \*\*Task Prioritization:\*\* Identifies overdue tasks, blocked tasks, and upcoming deadlines.

5\. \*\*AI Summarization:\*\* Sends email previews to the local Ollama model running Qwen 3.5:2b.

6\. \*\*Message Generation:\*\* Combines email highlights, schedules, tasks, reminders, and technology news.

7\. \*\*Telegram Delivery:\*\* Sends the consolidated briefing through a Telegram bot.



\## ⚙️ Setup



\### Prerequisites



\- Self-hosted n8n Community Edition

\- Ollama installed locally

\- Qwen 3.5:2b model

\- Google account with Gmail, Calendar, and Sheets access

\- Telegram bot created using BotFather



\### Installation



1\. Clone this repository.

2\. Import `workflows/morning-briefing.json` into n8n.

3\. Configure Gmail, Google Calendar, Google Sheets, and Telegram credentials.

4\. Install the local model:



&#x20;  ```bash

&#x20;  ollama pull qwen3.5:2b

&#x20;  ```



5\. Ensure Ollama is accessible from n8n at the configured API endpoint.

6\. Configure your Google Sheets task columns and timezone.

7\. Test each integration and activate the workflow.



\## 📋 Task Sheet Format



| Task | Due Date | Priority | Status | Notes |

|---|---|---|---|---|

| Complete DSA practice | 12/21/2026 | High | Pending | Arrays |

| Revise Java | 12/22/2026 | Medium | Pending | Collections |



\## 🔒 Privacy \& Security



\- Credentials should be configured through n8n credential management.

\- Never commit API keys, bot tokens, OAuth secrets, or personal identifiers.

\- Email content is processed locally by the configured Ollama model.

\- Keep the local Ollama service and n8n instance secured.



\## 🔮 Future Enhancements



\- Personalized technology news filtering.

\- GitHub trending repository updates.

\- Intelligent email urgency classification.

\- More advanced task recommendations.

\- Execution monitoring and failure notifications.

\- Historical briefing archive.



\## 📄 License



MIT License (if this repository is published under the MIT license).



\---



\*\*Built with n8n, JavaScript, and local AI.\*\*

