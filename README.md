# 🍽️ Mama Tee's Kitchen — AI Business Concierge

> Never miss a customer again. This n8n-powered AI system answers calls, takes orders, books reservations, and logs everything — 24 hours a day, 7 days a week, without lifting a finger.

**TSAcademy · AI Automation · Phoenix Cohort · Capstone Project**

---

## 💡 The Problem It Solves

Mama Tee's Kitchen is a beloved fast-casual Nigerian restaurant in Abuja. But during peak hours, calls go unanswered, customers hang up, and business walks out the door. This project changes that — permanently.

---

## ⚡ What It Does

- 🗣️ Greets every caller and answers questions about the menu, prices, opening hours, and delivery — instantly
- 🛒 Collects and confirms food orders — name, phone number, items, delivery or pickup
- 📅 Books table reservations and logs all the details without any manual effort
- 🔁 Escalates anything it can't handle and promises a callback — no customer left behind
- 📊 Pushes every order, reservation, and escalation straight into Airtable in real time
- 🤖 Includes a smart dashboard agent the owner can chat with to query their data

---

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| **n8n** | Workflow automation engine |
| **Vapi** | AI voice assistant — handles the phone calls |
| **Airtable** | Live database and owner dashboard |
| **OpenAI** | Language model powering the chat and dashboard agents |

---

## 🚀 Getting Started

1. Import `Mama_Tees.json` into your n8n instance — go to **Workflows → Import from file**
2. Add your credentials inside n8n — your Airtable Personal Access Token and your OpenAI API key
3. Update the Airtable base ID and table IDs to point to your own Airtable setup
4. Activate the workflow, then connect your Vapi voice assistant to the n8n webhook URL

> ⚠️ **Security reminder:** Never push real API keys or tokens to this repo. Always replace them with placeholders and store your secrets safely inside n8n's credentials manager.

---

## 📋 Project Details

| | |
|---|---|
| **Client** | Mrs. Teniola Adeyemi — Owner, Mama Tee's Kitchen |
| **Challenge** | Missed calls and lost customers during busy service hours |
| **Solution** | A fully automated AI concierge that never sleeps and never misses a call |
| **Programme** | TSAcademy AI Automation — Phoenix Cohort |

---

## 📍 Find Us

- 📍 14 Adetokunbo Ademola Crescent, Wuse 2, Abuja, FCT
- 📞 08123456789
- 📸 [@mamateeskitchen](https://instagram.com/mamateeskitchen)

---

*Built with dedication by a Phoenix Cohort student · TSAcademy AI Automation Programme*
