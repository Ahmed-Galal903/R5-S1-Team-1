# Smart Dental Clinic Booking Assistant

**DEPI Graduation Project · Round 5 · Team ID 243**
**Supervisor:** Eng. Marwan Ahmed

An AI-powered booking and follow-up system for dental clinics, built on **n8n**. Patients chat with an AI receptionist on **WhatsApp** or the **clinic website**. It shows services and prices, collects the patient's details, checks free times, asks for explicit confirmation, books the appointment and creates the patient file. It then sends reminders **24 hours** and **2 hours** before the visit and asks for **feedback** after it.

It runs on two tracks so any clinic can use it:

- **Dashboard (CRM) track:** bookings go to a doctor dashboard as *pending*; the doctor confirms or cancels them. The dashboard also holds patient files, visits, payments and the service price list (admin access only).
- **Google Sheets track:** the same logic with a separate agent connected to Google Sheets, for clinics without a CRM.

The agent handles booking, services and appointments only. It never gives medical advice.

## Video demo

▶️ **[Watch the demo video](https://drive.google.com/file/d/1qI5LROiEk23mnE9hGPy8b10HVSg73-Rt/view?usp=sharing)**

## Links

| | |
| --- | --- |
| Live application | https://same-smart-clinic.vercel.app/ |
| Presentation site | https://dental-clinic-presentation.vercel.app/ |
| Video demo | [Watch on Google Drive](https://drive.google.com/file/d/1qI5LROiEk23mnE9hGPy8b10HVSg73-Rt/view?usp=sharing) |
| Project description | [docs/Project_Description.pdf](docs/Project_Description.pdf) |
| Documentation | [docs/Project_Documentation.pdf](docs/Project_Documentation.pdf) |
| Final presentation | [docs/Final_Presentation.pptx](docs/Final_Presentation.pptx) |

## Repository structure

```
R5-S1-Team-1/
├── workflows/
│   └── chatbot_clinic.json            # n8n workflow: both agents, reminders, feedback, complaints, services sync
├── prompts/
│   └── booking_agent_system_prompt.md # system prompt of the booking agent
├── tests/
│   └── stress_test_agent.py           # functional, load and burst tests for the agent
├── sheets-template/                   # column headers for every Google Sheets tab
├── docs/                              # description, documentation, presentation
└── README.md
```

## How it works

1. The patient messages the clinic on WhatsApp (Evolution API) or the website chat (n8n Webhook). Voice notes, images and stickers are detected and the patient is asked to write the request.
2. The booking agent (LLM via OpenRouter, with conversation memory) understands the message in any form (Egyptian Arabic, Franco-Arabic, English, typos) and decides the intent: services, booking, change, cancel, complaint, feedback or medical question.
3. For a booking it matches the service, checks the patient file by phone, blocks a second active booking, checks the time slot, asks for confirmation, then saves the booking as *pending* and creates the profile if needed.
4. The doctor confirms or cancels the booking.
5. Scheduled workflows send a WhatsApp reminder 24 h and 2 h before the visit, and a feedback request after it. Complaints go through an n8n form that saves to the `problems` sheet and emails the clinic.

Clinic rules built into the agent: no cancellation on the same day, one change or cancellation per booking, and no new booking while another one is still active.

## n8n workflow sections

| Section | Trigger | What it does |
| --- | --- | --- |
| Booking agent (Sheets) | WhatsApp message or website Webhook | AI agent with Google Sheets tools: `get service1`, `check_phone1`, `open new file1`, `check_patient_booking`, `check1`, `create1`, `ubdate_booking1`, `log_booking_update`, `feedback1` |
| Booking agent (Dashboard) | WhatsApp message or website Webhook | Same agent with HTTP tools to the dashboard API |
| Reminder 24 h | Every 30 min | Finds tomorrow's bookings at this time and sends a WhatsApp reminder |
| Reminder 2 h | Every 30 min | Finds today's bookings two hours from now and sends a reminder |
| Feedback | Booking status set to مكتمل / dashboard webhook | Sends a WhatsApp feedback request; the agent saves the reply |
| Complaints | n8n form | Saves to `problems` and emails the clinic |
| Services sync | Daily at 08:00 | Copies services and prices from the dashboard to the n8n data table |
| Response log | After every reply | Logs message, reply and response time to `register` |

## Data (Google Sheets track)

| Sheet | Columns |
| --- | --- |
| `patients` | name, phone, age, gender |
| `appointment` | name, phone, serviceName, date, time, status |
| `feedback` | patientName, phone, rating, comment, date |
| `problems` | name, phone, message, status, response |
| `ubdate` | name, phone, serviceName, date, time, status |
| `register Agint AI` | message_patient, response_ai, hour_message_patient, hour_response_ai, take_AI_response, day, sission_id |

Booking status: `قيد الانتظار` (pending) → `مؤكد` (confirmed) / `تم التعديل` (changed) / `ملغي` (cancelled) / `مكتمل` (completed).

## Setup

**You need:** an n8n instance, an OpenRouter API key, an Evolution API instance linked to the clinic's WhatsApp number, and a Google account (Sheets + Gmail).

1. Create a Google Sheet with the tabs and headers above (`sheets-template/`).
2. In n8n, **Import from File** → `workflows/chatbot_clinic.json`.
3. Replace `YOUR_GOOGLE_SHEET_ID` in the Google Sheets nodes with your sheet, `clinic-admin@example.com` in the Gmail node with the clinic's email, and `YOUR_MOCKAPI_ID` in the Dashboard-track HTTP nodes with your API.
4. Add credentials: OpenRouter, Google Sheets, Google Sheets Trigger, Gmail, Evolution API.
5. In the system prompt, replace `YOUR-N8N-DOMAIN` with your n8n URL so the complaint form link works.
6. Point the Evolution API webhook to the WhatsApp trigger's production URL, and the website chat to `POST /webhook/clinic-chat` with `{"message": "...", "sessionId": "..."}`.
7. Activate the workflow and send a test message.

No API keys, passwords or real patient data are stored in this repository.

## Testing

```bash
python tests/stress_test_agent.py --url http://localhost:5678/webhook/clinic-chat --skip-writes
python tests/stress_test_agent.py --url http://localhost:5678/webhook/clinic-chat --mode all --users 5
```

- **functional:** ~40 conversations with messy, tricky and adversarial messages (slang, Franco-Arabic, typos, two requests in one, medical questions, prompt injection, privacy, voice notes).
- **load:** many conversations at once; reports median and p95 response time and errors.
- **burst:** several messages from the same patient at the same moment.

Results are saved to a CSV file with a PASS/FAIL reason for every reply.

Earlier test session (20 messages): median reply time **6 s**, **12 of 20** replies in 7 s or less, slowest 2 min 26 s.

## Tech stack

n8n · OpenRouter (GPT-4o-mini) · Evolution API (WhatsApp) · Google Sheets · Gmail · React · TypeScript · Vite · Vercel

## Team 243

| Name | Role |
| --- | --- |
| Ahmed Mohamed Galal Mehana | Team Leader |
| Ahmed Abd El Raheem Nour El Dien Ebied | Team Member |
| Alzahraa Ayman Mohamed Hissin | Team Member |
| Norhan Emad eldeen Abd ellateef Mohammed | Team Member |
| Roaa Yasser Saleh Halemy | Team Member |
| Yassa Helmi Gad Khalil | Team Member |

**Supervisor:** Eng. Marwan Ahmed
