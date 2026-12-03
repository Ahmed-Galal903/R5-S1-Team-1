<p align="center">
  <img src="assets/banner.png" alt="Smart Dental Clinic Booking Assistant" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/OpenRouter-GPT--4o--mini-6366F1?style=for-the-badge&logo=openai&logoColor=white" alt="OpenRouter">
  <img src="https://img.shields.io/badge/WhatsApp-Evolution_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  <img src="https://img.shields.io/badge/Google_Sheets-Data-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets">
  <br>
  <img src="https://img.shields.io/badge/React-TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
  <img src="https://img.shields.io/badge/DEPI-Round_5_·_Team_243-047954?style=for-the-badge" alt="DEPI Team 243">
</p>

<p align="center">
  <a href="https://same-smart-clinic.vercel.app/"><b>🌐 Live App</b></a> &nbsp;·&nbsp;
  <a href="https://drive.google.com/file/d/1qI5LROiEk23mnE9hGPy8b10HVSg73-Rt/view?usp=sharing"><b>▶️ Video Demo</b></a> &nbsp;·&nbsp;
  <a href="https://dental-clinic-presentation.vercel.app/"><b>🖥️ Presentation Site</b></a> &nbsp;·&nbsp;
  <a href="docs/Project_Documentation.pdf"><b>📘 Documentation</b></a>
</p>

---

## 🦷 About the project

An AI-powered booking and follow-up system for dental clinics, built on **n8n**. Patients chat with an AI receptionist on **WhatsApp** or the **clinic website**. It shows services and prices, collects the patient's details, checks free times, asks for explicit confirmation, books the appointment and creates the patient file. It then sends reminders **24 hours** and **2 hours** before the visit and asks for **feedback** after it.

The agent handles booking, services and appointments only. It never gives medical advice.

| ❌ The problem | ✅ Our solution |
| --- | --- |
| Reception spends hours answering the same questions about services, prices and free times | An AI receptionist answers 24/7 on WhatsApp and the website |
| Appointments overlap or get forgotten | Slot checking before every booking, plus two automatic reminders |
| Patient feedback is hard to collect | A WhatsApp feedback request after every completed visit |
| Many clinics have no CRM | A full Google Sheets track for clinics without a system |

## 🔀 Two tracks, one system

| 🖥️ Dashboard (CRM) track | 📊 Google Sheets track |
| --- | --- |
| Bookings arrive in a doctor dashboard as *pending*; the doctor confirms or cancels them | Same booking logic with a separate agent connected to Google Sheets |
| Patient files, visits, payments and the service price list | Tabs for appointments, patients, feedback, complaints and logs |
| Admin-only access for the doctor | Lightweight: no system to buy or install |

## 📸 Screenshots

<table>
  <tr>
    <td align="center"><b>Patient interface</b><br><img src="assets/patient-interface.png" alt="Patient interface" width="100%"></td>
    <td align="center"><b>Doctor dashboard</b><br><img src="assets/doctor-dashboard.png" alt="Doctor dashboard" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>AI assistant chat</b><br><img src="assets/ai-chat.png" alt="AI assistant chat" width="100%"></td>
    <td align="center"><b>Booking agent workflow (n8n)</b><br><img src="assets/booking-agent-workflow.png" alt="Booking agent workflow" width="100%"></td>
  </tr>
</table>

<sub>Real patient data is hidden in all screenshots.</sub>

## 🏗️ Architecture

```mermaid
flowchart LR
    P([👤 Patient]) --> W[💬 WhatsApp<br/>Evolution API]
    P --> S[🌐 Website chat<br/>n8n Webhook]
    W --> A{{🤖 Booking agent on n8n<br/>LLM via OpenRouter + memory}}
    S --> A
    A --> D[(🖥️ Dashboard CRM<br/>HTTP tools)]
    A --> G[(📊 Google Sheets<br/>Sheets tools)]
    D --> DR[👨‍⚕️ Doctor confirms<br/>or cancels]
    D --> R[⏰ Scheduled workflows<br/>reminders · feedback · sync]
    G --> R
    R -->|WhatsApp| P

    classDef agent fill:#047954,stroke:#047954,color:#fff
    classDef store fill:#EAF1F8,stroke:#336EA8,color:#1F2A30
    classDef sched fill:#FBF5DD,stroke:#D7B119,color:#1F2A30
    class A agent
    class D,G store
    class R sched
```

## 🧭 Patient journey

1. 💬 The patient writes in any style: Egyptian Arabic, Franco-Arabic, English or with typos. Voice notes, images and stickers are detected, and the patient is asked to write the request.
2. 🧠 The agent understands the intent: services, booking, change, cancel, complaint, feedback or a medical question.
3. 📋 For a booking it matches the service, checks the patient file by phone, blocks a second active booking, checks the slot and asks for confirmation.
4. ✅ The booking is saved as *pending* and the patient profile is created if needed.
5. 👨‍⚕️ The doctor confirms or cancels it.
6. ⏰ WhatsApp reminders go out 24 h and 2 h before the visit, then a feedback request after it.

**Clinic rules built into the agent:** no cancellation on the same day · one change or cancellation per booking · no new booking while another one is still active.

## ⚙️ n8n workflow sections

| Section | Trigger | What it does |
| --- | --- | --- |
| 🤖 Booking agent (Sheets) | WhatsApp message or website Webhook | AI agent with tools: `get service1`, `check_phone1`, `open new file1`, `check_patient_booking`, `check1`, `create1`, `ubdate_booking1`, `log_booking_update`, `feedback1` |
| 🤖 Booking agent (Dashboard) | WhatsApp message or website Webhook | Same agent with HTTP tools to the dashboard API |
| ⏰ Reminder 24 h | Every 30 min | Finds tomorrow's bookings at this time and sends a WhatsApp reminder |
| ⏰ Reminder 2 h | Every 30 min | Finds today's bookings two hours from now and sends a reminder |
| ⭐ Feedback | Booking marked مكتمل / dashboard webhook | Sends a WhatsApp feedback request; the agent saves the reply |
| 📝 Complaints | n8n form | Saves to `problems` and emails the clinic |
| 🔄 Services sync | Daily at 08:00 | Copies services and prices from the dashboard to the n8n data table |
| 📈 Response log | After every reply | Logs message, reply and response time to `register` |

## 🗂️ Repository structure

```
R5-S1-Team-1/
├── workflows/
│   └── chatbot_clinic.json            # n8n workflow: agents, reminders, feedback, complaints, sync
├── prompts/
│   └── booking_agent_system_prompt.md # system prompt of the booking agent
├── tests/
│   └── stress_test_agent.py           # functional, load and burst tests for the agent
├── sheets-template/                   # column headers for every Google Sheets tab
├── docs/                              # description, documentation, presentation
├── assets/                            # banner and screenshots for this page
└── README.md
```

## 📊 Data (Google Sheets track)

| Sheet | Columns |
| --- | --- |
| `patients` | name, phone, age, gender |
| `appointment` | name, phone, serviceName, date, time, status |
| `feedback` | patientName, phone, rating, comment, date |
| `problems` | name, phone, message, status, response |
| `ubdate` | name, phone, serviceName, date, time, status |
| `register Agint AI` | message_patient, response_ai, hour_message_patient, hour_response_ai, take_AI_response, day, sission_id |

**Booking status:** `قيد الانتظار` pending → `مؤكد` confirmed · `تم التعديل` changed · `ملغي` cancelled · `مكتمل` completed

## 🚀 Setup

**You need:** an n8n instance, an OpenRouter API key, an Evolution API instance linked to the clinic's WhatsApp number, and a Google account (Sheets + Gmail).

1. Create a Google Sheet with the tabs and headers above (see `sheets-template/`).
2. In n8n, **Import from File** → `workflows/chatbot_clinic.json`.
3. Replace `YOUR_GOOGLE_SHEET_ID` in the Google Sheets nodes, `clinic-admin@example.com` in the Gmail node, and `YOUR_MOCKAPI_ID` in the Dashboard-track HTTP nodes.
4. Add credentials: OpenRouter, Google Sheets, Google Sheets Trigger, Gmail, Evolution API.
5. In the system prompt, replace `YOUR-N8N-DOMAIN` with your n8n URL so the complaint form link works.
6. Point the Evolution API webhook to the WhatsApp trigger's production URL, and the website chat to `POST /webhook/clinic-chat` with `{"message": "...", "sessionId": "..."}`.
7. Activate the workflow and send a test message.

> 🔒 No API keys, passwords or real patient data are stored in this repository.

## 🧪 Testing

```bash
python tests/stress_test_agent.py --url http://localhost:5678/webhook/clinic-chat --skip-writes
python tests/stress_test_agent.py --url http://localhost:5678/webhook/clinic-chat --mode all --users 5
```

| Mode | What it checks |
| --- | --- |
| **functional** | ~40 conversations with messy, tricky and adversarial messages: slang, Franco-Arabic, typos, two requests in one, medical questions, prompt injection, privacy, voice notes |
| **load** | Many conversations at once; reports median and p95 response time and errors |
| **burst** | Several messages from the same patient at the same moment |

Results are saved to a CSV file with a PASS/FAIL reason for every reply.

**Earlier test session (20 messages):** median reply time **6 s** · **12 of 20** replies in 7 s or less · slowest 2 min 26 s

## 👥 Team 243

| Name | Role |
| --- | --- |
| **Ahmed Mohamed Galal Mehana** | 🏅 Team Leader |
| Ahmed Abd El Raheem Nour El Dien Ebied | Team Member |
| Alzahraa Ayman Mohamed Hissin | Team Member |
| Norhan Emad eldeen Abd ellateef Mohammed | Team Member |
| Roaa Yasser Saleh Halemy | Team Member |
| Yassa Helmi Gad Khalil | Team Member |

**Supervisor:** Eng. Marwan Ahmed

---

<p align="center"><sub>Built for the Digital Egypt Pioneers Initiative (DEPI) · AI Automation track · 2026</sub></p>
