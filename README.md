# Dozify (Smartconsultation) — Smart AI-Powered Pre-Consultation System

**MERN • AI • Cloud • Healthcare**

Dozify is an AI-driven healthcare platform that streamlines the pre-consultation workflow for hospitals and clinics—helping doctors handle heavy patient loads, overcome language barriers, and review medical reports before the patient enters the room.

🔗 **Live Demo:** [smartconsultation.vercel.app](https://smartconsultation.vercel.app)

---

## 🚨 Problem
- **Time constraints:** Doctors often cannot consult every patient effectively due to long queues.
- **Language barriers:** Miscommunication between patients and doctors slows down diagnosis.
- **Report overload:** Analyzing complex medical reports manually is time-consuming, especially in rural clinics.
- **Lost history:** Patients frequently misplace prescriptions, leading to repeated or incomplete treatments.

## 💡 Solution
Patients submit symptoms before their appointment via **voice notes in their regional language** and upload prior **medical reports**.

Before the consultation begins, the doctor dashboard displays:
- Original patient symptom audio
- AI-generated transcript & translation
- Summarized symptoms and AI-analyzed medical reports
- Next-patient details in the queue for faster preparation

---

## 🔑 Key Features
- **Multilingual Voice Intake:** Capture symptoms in regional languages and transcribe/translate via OpenAI Whisper.
- **AI Symptom Summarization & Report Analysis:** Automatically summarize patient inputs and extract key insights from uploaded reports using Llama 3.1 and AWS Textract.
- **Doctor Queue Dashboard:** View upcoming patient details and medical history in advance.
- **Secure Cloud Storage:** Store patient audio and medical reports in Amazon S3 (IAM-controlled) with references persisted in MongoDB.
- **Low-Latency Edge APIs:** Cloudflare Workers handle scalable API routing.

---

## 🏗️ System Flow
```text
Patient (React UI)
  ├── Uploads Symptom Audio ──► OpenAI Whisper (Transcription & Translation) ──► Llama 3.1 (Summary)
  └── Uploads Medical Report ──► AWS S3 (IAM) + AWS Textract (Extraction) ──► MongoDB (References)
                                                                                    │
                                                                                    ▼
                                                                      Doctor Dashboard (Queue & Insights)
---

## 🛠️ Tech Stack
| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Tailwind CSS |
| **Backend** | Node.js, Express, Cloudflare Workers |
| **Database** | MongoDB |
| **AI / ML** | OpenAI Whisper, Llama 3.1 |
| **Cloud** | AWS (S3, Textract, IAM), Vercel |

⚙️ Local Setup
# 1. Clone the repository
git clone [https://github.com/yogeshkumar213/Smartconsultation.git](https://github.com/yogeshkumar213/Smartconsultation.git)
cd Smartconsultation

# 2. Backend setup
cd backend
npm install
# Add your .env file (MongoDB URI, AWS keys, OpenAI API key, etc.)
npm start

# 3. Frontend setup
cd ../frontend
npm install
npm run dev
