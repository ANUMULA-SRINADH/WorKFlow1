# WorKFlow1
This is an AI workflow built in using n8n. That help us to schedule our events in to our google calender with a simple message. This demonstartes us how we can automate our day to day activities using AI.
🧠 AI Agent Workflow — Calendar Booking Automation
📘 Overview

This project demonstrates an AI-powered workflow built using n8n, OpenAI, and Google Calendar API.
The AI agent receives natural-language messages from users (like “Schedule a meeting tomorrow at 3 PM”) and automatically creates a calendar event if the time slot is free.

⚙️ How It Works

The workflow connects the following key components:

🗨️ Chat Trigger (When chat message received)

  > Starts the workflow whenever a human message is received.

🤖 AI Agent (LangChain Agent)

  > Acts as an intelligent calendar assistant.

  > Parses the message, understands user intent, checks availability, and creates events automatically.

  > Uses system prompts to define behavior and context (current time, region, etc.).

  > Uses the Asia/Kolkata timezone for accurate scheduling.

💬 OpenAI Chat Model (gpt-4.1-mini)

  > Handles natural language understanding and intent extraction.

  > Converts free-form text like “book lunch with Raj at 2 PM” into structured time and event details.

📅 Google Calendar Tool

  > Interacts with the user’s calendar via the Google Calendar API.

  > Creates new events using extracted start_time and end_time parameters.

Requires a valid OAuth2 connection and a configured calendar email ID.

🧩 Workflow Architecture
[When chat message received] ─▶ [AI Agent]
          │                          │
          │                          ├── uses ▶ [OpenAI Chat Model]
          │                          └── uses ▶ [Google Calendar Tool]

🔑 Setup Instructions

Clone this repository

        git clone https://github.com/<your-username>/AI-Calendar-Agent.git
        cd AI-Calendar-Agent


Import the Workflow into n8n

Go to your n8n dashboard → “Workflows” → “Import from File”.

Select AI WorkFlow1.json.

Configure Credentials

Replace placeholder values in the workflow with your own:

OpenAI API Key

Google Calendar OAuth2 credentials

Calendar email ID

Activate the Workflow

Once configured, activate it in n8n.

The AI will now respond to new chat messages and automatically book calendar events.

🧰 Tech Stack

n8n – Workflow automation platform

LangChain – To build the AI agent logic

OpenAI GPT-4.1-mini – For natural language understanding

Google Calendar API – To create and manage calendar events

Timezone: Asia/Kolkata

🚀 Example Usage

User message:

"Schedule a project meeting with the AI team tomorrow at 11 AM."


AI response:

"Your calendar is free at 11 AM tomorrow. I’ve created the event 'Project Meeting with AI Team'."


Result:

Event automatically created in Google Calendar with correct time and title.

🌟 Features

✅ Fully automated event booking
✅ Real-time natural-language understanding
✅ Integrated with Google Calendar
✅ Handles contextual scheduling and time zones
✅ Built using modular n8n nodes

🧭 Future Enhancements

Support recurring events and reminders

Integrate with Outlook / Apple Calendar

Add support for user preferences and smart conflict resolution

Extend to multi-user scheduling scenarios

🧑‍💻 Author

Developed by Anumula Srinadh
(AI Engineer & Automation Enthusiast)
