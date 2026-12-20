\# Architecture – Personal Morning Briefing Agent



\## 1. Overview



The Personal Morning Briefing Agent is an automated workflow built using \*\*n8n\*\*. It collects information from multiple services, processes and organizes the data using JavaScript, uses a locally hosted LLM to summarize unread emails, and delivers a consolidated morning briefing through Telegram.



The workflow is configured to run every day at \*\*7:30 AM (Asia/Kolkata)\*\*.



\## 2. System Architecture



```mermaid

flowchart TD

&#x20;   A\["Schedule Trigger<br/>7:30 AM IST"]



&#x20;   A --> B\["Gmail<br/>Unread Emails"]

&#x20;   A --> C\["Google Calendar<br/>Events"]

&#x20;   A --> D\["Hacker News RSS<br/>Tech News"]

&#x20;   A --> E\["Google Sheets<br/>Tasks"]



&#x20;   E --> F\["JavaScript<br/>Task Filtering"]

&#x20;   

&#x20;   B --> G\["Merge Data Sources"]

&#x20;   C --> G

&#x20;   D --> G

&#x20;   F --> G



&#x20;   G --> H\["JavaScript<br/>Prepare Briefing Context"]



&#x20;   H --> I\["Ollama API<br/>Qwen 3.5:2b"]

&#x20;   

&#x20;   I --> J\["JavaScript<br/>Build Telegram Message"]

&#x20;   J --> K\["Telegram Bot<br/>Send Briefing"]

```



\## 3. Workflow Components



\### 3.1 Schedule Trigger



\- \*\*Tool:\*\* n8n Schedule Trigger

\- \*\*Frequency:\*\* Daily

\- \*\*Execution time:\*\* 7:30 AM

\- \*\*Timezone:\*\* Asia/Kolkata



The trigger starts the workflow and initiates data collection from the configured sources.



\### 3.2 Gmail Integration



\- \*\*Service:\*\* Gmail API through n8n Gmail node

\- \*\*Data collected:\*\* Unread emails received within the last 24 hours.

\- \*\*Extracted information:\*\*

&#x20; - Sender

&#x20; - Email subject

&#x20; - Preview snippet



The collected email information is passed to the JavaScript processing stage.



\### 3.3 Google Calendar Integration



\- \*\*Service:\*\* Google Calendar API

\- \*\*Data collected:\*\* Calendar events from the beginning of the current day through the following month.



JavaScript processes the retrieved events and organizes them into a readable schedule, distinguishing today's events from upcoming events.



\### 3.4 Technology News – Hacker News



\- \*\*Source:\*\* Hacker News RSS feed

\- \*\*Feed URL:\*\* https://hnrss.org/frontpage



The workflow retrieves technology news from the RSS feed, ranks stories using their available point scores, and selects the top seven stories for the briefing.



\### 3.5 Google Sheets – Task Management



\- \*\*Service:\*\* Google Sheets API

\- \*\*Sheet:\*\* Morning Briefing Tasks



The spreadsheet acts as the task input source.



The workflow reads task records and uses JavaScript to exclude completed tasks and records with empty statuses.



Task processing organizes pending tasks by priority and due date and identifies important conditions such as:



\- Overdue tasks

\- Tasks due today

\- Blocked tasks



This allows important tasks and reminders to appear in the morning briefing.



\## 4. Data Processing Layer



JavaScript Code nodes handle the transformation and organization of the collected information.



The processing layer is responsible for:



1\. Cleaning text and removing unwanted whitespace and invisible characters.

2\. Identifying the type of incoming data.

3\. Organizing emails, calendar events, news articles, and tasks.

4\. Formatting dates and times using the Asia/Kolkata timezone.

5\. Calculating summary counts.

6\. Preparing the final briefing sections.

7\. Creating an email summarization prompt for the local LLM.



The data sources are combined using an n8n Merge node before the main briefing context is prepared.



\## 5. Local AI Processing



\### Ollama + Qwen



\- \*\*Runtime:\*\* Ollama

\- \*\*Model:\*\* Qwen 3.5:2b

\- \*\*Communication:\*\* HTTP POST request

\- \*\*Endpoint:\*\* `http://127.0.0.1:11434/api/generate`



The workflow sends the email summarization prompt to the locally running Ollama API.



The model receives the following information for each email:



\- Sender

\- Subject

\- Email preview snippet (up to 200 characters)



It generates a short description and classifies each email into categories such as:



\- Opportunity

\- Action needed

\- Newsletter

\- Promo



The model is used specifically for email summarization. The remaining data processing and task organization are handled using JavaScript.



\### Why Local AI?



Using Ollama allows the workflow to perform email summarization locally rather than depending on a paid cloud-based LLM API.



\## 6. Telegram Notification



After AI processing, another JavaScript node builds the final briefing message.



The message includes:



1\. Morning greeting and date

2\. Unread email highlights

3\. Today's schedule and upcoming events

4\. Technology news

5\. Pending tasks

6\. Important reminders



The workflow includes a fallback mechanism: if the model does not return a usable response, the email section falls back to a plain sender and subject list.



The final message is sent through the Telegram Bot API.



The message is also truncated when necessary to stay within Telegram's message-length limit.



\## 7. Technology Stack



| Component | Technology |

|---|---|

| Workflow Automation | n8n |

| Data Processing | JavaScript |

| Local AI Runtime | Ollama |

| Language Model | Qwen 3.5:2b |

| Email Integration | Gmail API |

| Calendar Integration | Google Calendar API |

| Task Management | Google Sheets API |

| Technology News | Hacker News RSS |

| Notifications | Telegram Bot API |



\## 8. Privacy and Security



The project uses locally hosted AI for email summarization.



The workflow sends only the sender, subject, and preview snippet to the local Ollama endpoint rather than sending complete email bodies.



API credentials are configured through n8n's credential management system.



When publishing the workflow JSON, remove or replace personal identifiers such as chat IDs, spreadsheet IDs, account addresses, webhook IDs, and internal instance identifiers.



Never commit API tokens, OAuth credentials, or other secrets to the repository.



\## 9. Execution Requirements



To run the workflow, the following components must be available:



\- n8n instance

\- Ollama running locally

\- Qwen 3.5:2b model downloaded in Ollama

\- Configured Gmail OAuth credentials

\- Configured Google Calendar OAuth credentials

\- Configured Google Sheets OAuth credentials

\- Configured Telegram Bot credentials

\- A Google Sheet containing task records



The workflow's local Ollama endpoint assumes that n8n can access the host machine through `127.0.0.1`.



\## 10. Current Implementation Status



The exported workflow contains the configured integrations, processing nodes, AI request, and Telegram notification steps.



The workflow is currently exported in an \*\*inactive state\*\*. Successful end-to-end execution and scheduled delivery should be verified before treating the automation as production-ready.



\---



\*\*Project:\*\* Personal Morning Briefing Agent  

\*\*Architecture:\*\* Event-triggered data collection, JavaScript processing, local LLM summarization, and Telegram notification.

