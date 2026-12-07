<div align="center">

# ✉️ AI-Powered Gmail Assistant (n8n + Gemini)

**A zero-cost automated Gmail triage workflow that classifies incoming emails with Google Gemini 2.5 Flash, drafts contextual replies, and stars priority alerts.**

![n8n](https://img.shields.io/badge/Workflow-n8n-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Gemini_2.5_Flash-4285F4?logo=googlegemini&logoColor=white)
![Gmail API](https://img.shields.io/badge/Integration-Gmail_OAuth2-EA4335?logo=gmail&logoColor=white)
![Cost](https://img.shields.io/badge/Software_Cost-%240_Free_Tier-10b981)
[![License: MIT](https://img.shields.io/badge/license-MIT-10b981)](LICENSE)

[**⬇ Workflow File (`gmail-ai-assistant.json`)**](gmail-ai-assistant.json) · [**Architecture**](#-workflow-architecture) · [**5-Minute Setup**](#-5-minute-setup-guide) · [**Report an Issue**](https://github.com/AHMED-itsme/AI-Email-Assistant-n8n/issues)

<br />

<img width="100%" alt="AI Email Assistant n8n Workflow Canvas" src="https://github.com/user-attachments/assets/b6438dfe-5039-4a66-86e5-c465de6fa50a" />

</div>

---

## Overview

**AI-Email-Assistant-n8n** automates inbox triage without risking unwanted auto-sent emails. Running on **self-hosted n8n** and the **Google Gemini 2.5 Flash** API free tier, it monitors new messages in Gmail, reads the full sender/subject/body context, classifies each message into **`REPLY`**, **`STAR`**, or **`IGNORE`**, and automatically prepares a threaded reply draft or stars high-importance notifications.

---

## 🔄 Workflow Architecture

```mermaid
flowchart LR
    T["Gmail Trigger\n(Polls every 1 min)"] --> G["Get Full Message\n(Sender, Subject & Text)"]
    G --> C["Gemini 2.5 Flash\nTriage Classifier"]
    C --> S{"Switch Router"}
    S -->|"REPLY"| W["Gemini 2.5 Flash\n5–10 Line Reply Writer"]
    W --> D["Create Gmail Draft\n(In Original Thread)"]
    S -->|"STAR"| L["Add STARRED Label\n(Bank / School / Urgent)"]
    S -->|"IGNORE"| I["Skip Promos & Spam"]
```

---

## ✨ Key Features

| Feature | Details |
| :--- | :--- |
| **3-Way Smart Triage** | Uses **Gemini 2.5 Flash** to classify incoming emails strictly into `REPLY` (questions & work requests), `STAR` (bank alerts, receipts, school/financial updates), or `IGNORE` (newsletters & promotions). |
| **Human-in-the-Loop Drafting** | Generates concise, professional 5–10 line replies and saves them directly as **threaded Gmail Drafts** (`Re: <Subject>`) addressed to the original sender — ready for your quick review before sending. |
| **Automatic Priority Starring** | Applies Gmail's native `STARRED` label to important informational messages that require visibility rather than a written response. |
| **Configurable Trigger Filter** | Pre-configured with a customizable Gmail search filter (`subject:(URGENT OR money OR work OR school)`) so only relevant messages consume LLM tokens. |
| **\$0 Software Stack** | Designed to run completely free using self-hosted **n8n** (Docker / npx) + **Google AI Studio** free-tier Gemini API + **Google Cloud Gmail OAuth2**. |

---

## 🚀 5-Minute Setup Guide

### 1. Prerequisites
- A running [**n8n**](https://n8n.io/) instance (`npx n8n` or Docker: `docker run -it --rm -p 5678:5678 n8nio/n8n`)
- A free **Google Gemini API Key** from [**Google AI Studio**](https://aistudio.google.com/apikey)
- **Gmail OAuth2 Credentials** configured in Google Cloud Console *(see [n8n Gmail OAuth2 Docs](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/))*

### 2. Import the Workflow
1. Download [`gmail-ai-assistant.json`](gmail-ai-assistant.json) from this repository.
2. In your n8n editor, click **⋯ (Menu) → Import from File...** and select `gmail-ai-assistant.json`.

### 3. Connect Your Credentials
1. **Gmail Nodes** (`Gmail Trigger`, `Get a message`, `Create a draft`, and `Add label to message`):
   - Open each node and select your connected **Gmail OAuth2** account.
2. **Gemini HTTP Request Nodes** (`HTTP Request1` classifier & `HTTP Request` reply writer):
   - Replace `YOUR_API_KEY_HERE` in the request URL with your Gemini API key *(or store it in an n8n Query Auth credential)*.

### 4. Customize & Activate
- *(Optional)* Edit the **Gmail Trigger → Filters → Search** query (default: `subject:(URGENT OR urgent OR money OR work OR school OR test)`) or remove the filter to triage your entire `label:INBOX -from:me`.
- Click **Test workflow** with a sample email, then toggle **Active** in the top-right corner.

---

## 🗂️ Repository Contents

```text
AI-Email-Assistant-n8n/
├── gmail-ai-assistant.json   # Ready-to-import n8n workflow template (sanitized credentials)
├── .gitattributes            # Enables JSON language detection on GitHub
├── LICENSE                   # MIT License
└── README.md                 # Architecture & setup documentation
```

---

## 📄 License

Created by [**AHMED-itsme**](https://github.com/AHMED-itsme) · Distributed under the [MIT License](LICENSE).
