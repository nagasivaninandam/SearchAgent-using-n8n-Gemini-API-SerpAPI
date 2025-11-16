---

## 📘 **Project Overview**

This project is an **AI-based Search Assistant** built using **n8n**, designed to respond to user queries intelligently and perform **real-time web searches** whenever needed. It combines **LLM reasoning**, **memory**, and **live data fetching**, making the system more accurate, contextual, and helpful.

![AI Agent](https://github.com/nagasivaninandam/SearchAgent-using-n8n-Gemini-API-SerpAPI/blob/master/Search%20Agent.png)
---

## 🧠 **What This Application Does**

* Accepts user questions through a chat interface
* Uses an AI model to understand and respond naturally
* Searches the internet when real-time or factual information is required
* Remembers past conversation context
* Returns clear and concise answers to the user

---

## 🏗️ **Technologies / Components Used**

| Component                                 | Purpose                                              |
| ----------------------------------------- | ---------------------------------------------------- |
| **n8n workflow automation**               | Base platform and execution flow                     |
| **Google Gemini Chat Model**              | Main AI brain for reasoning and response generation  |
| **Simple Memory Node**                    | Stores past messages for contextual replies          |
| **SerpAPI (Google Search / Google News)** | Fetches live & updated information from the internet |
| **AI Agent Node**                         | Decides when to answer vs. when to search            |

---

## 🔡 **Input to Application**

Users can enter natural language questions such as:

* *“What is the current weather in Hyderabad?”*
* *“Top trending news now”*
* *“Who won the recent cricket match?”*
* *“Tell me popular foods in Hyderabad”*

The agent automatically decides whether to answer from knowledge or perform a search.

---

## 📤 **Output from Application**

The system returns:

* Real-time updated information (news, weather, facts, trends, etc.)
* Normal conversational text responses
* Context-aware answers based on previous messages
* Verified search-based results when required

Example Output:

![Output Screenshot](https://github.com/nagasivaninandam/SearchAgent-using-n8n-Gemini-API-SerpAPI/blob/master/Output%20Chat.png)

---

## ⭐ Why This Application Is Useful

* Provides **factual and up-to-date** answers, unlike standard chatbots
* Supports **contextual, continuous conversation**
* Can be extended to **WhatsApp, Telegram, Slack, APIs, or websites**
* Easy to modify and scale with additional tools

---
