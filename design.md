AI-Powered Citizen Services Assistant for Bharat - Design Document

1. System Architecture Overview
The system is designed as a modular AI assistant platform supporting multilingual chat + voice interfaces.

High-Level Components
1. Frontend (Web/Mobile UI)
2. Backend API Service
3. AI/NLP Engine
4. Scheme Knowledge Base
5. Eligibility Engine
6. Complaint/Grievance Router
7. Database
8. Integrations (optional/mock)

---

2. Architecture Diagram (Text)
User (Chat/Voice)
   |
   v
Frontend UI (Web/Mobile)
   |
   v
Backend API Gateway
   |
   +--> Language Detection + Translation Layer
   |
   +--> AI Assistant (LLM + Retrieval)
   |        |
   |        +--> Scheme Knowledge Base (RAG)
   |
   +--> Eligibility Engine (Rules + User Profile)
   |
   +--> Status Tracking Module (Mock/API)
   |
   +--> Grievance Module (Classification + Routing)
   |
   v
Database (Users, Sessions, Complaints, Logs)

---

3. Tech Stack (Suggested)
Frontend
- React / Next.js (web dashboard)
- Optional: Flutter for mobile app

Backend
- Python FastAPI / Node.js Express
- REST APIs

AI/NLP
- Multilingual NLP: IndicBERT / mBERT / or API-based LLM
- RAG: Vector DB + embeddings
- Translation: IndicTrans2 / any translation API
- Speech-to-Text: Whisper / cloud STT
- Text-to-Speech: Coqui TTS / cloud TTS

Storage
- PostgreSQL / MongoDB
- Vector DB: FAISS / Pinecone / Chroma

Hosting
- AWS / Render / Vercel (frontend)
- Docker for deployment

---

4. Data Flow
4.1 Scheme Query Flow
1. User asks: “Mere liye kaun si yojana hai?”
2. Frontend sends message to backend
3. Backend detects language
4. Query is converted to internal format (Hindi/English)
5. AI assistant performs retrieval from scheme KB
6. AI generates answer in user language
7. Response returned to user

4.2 Eligibility Check Flow
1. User selects scheme
2. System asks for required profile fields
3. Eligibility engine evaluates rule conditions
4. System returns:
   - Eligible/Not eligible
   - Explanation + next steps

4.3 Grievance Filing Flow
1. User submits complaint by text/voice
2. System transcribes voice (if required)
3. Classifier detects category + urgency
4. Routing engine assigns department
5. Complaint ID generated and stored
6. Confirmation returned to user

---

5. Database Design (Basic)
Tables/Collections
Users
- user_id (PK)
- name (optional)
- phone/email (optional)
- state
- preferred_language
- created_at

Sessions
- session_id (PK)
- user_id (FK)
- messages (JSON)
- created_at

Schemes
- scheme_id (PK)
- scheme_name
- category
- state_or_central
- description
- eligibility_rules (JSON)
- documents_required (JSON)
- apply_steps (JSON)
- official_link

Complaints
- complaint_id (PK)
- user_id (FK)
- category
- description
- location
- department_assigned
- status (open/in-progress/resolved)
- created_at

---

6. Eligibility Engine Design
Eligibility logic will be rule-based for MVP.

Example rule format:
```json
{
  "min_age": 18,
  "max_income": 200000,
  "state": ["Bihar", "UP"],
  "gender": ["female"]
}
