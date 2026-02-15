# Sarkar Mitra – Design Document

## 1. System Architecture Overview

The system follows a layered architecture:

1. Frontend Layer
2. Backend API Layer
3. Decision & AI Layer
4. Data Layer

---

## 2. High-Level Architecture

User
→ Frontend (Web/Mobile)
→ API Server
→ Eligibility Rule Engine
→ Scheme Database
→ Document Verification (OCR)
→ LLM Explanation
→ Response to User

---

## 3. Component Design

### 3.1 Frontend Layer
- React-based web application
- Voice input using Web Speech API
- Displays:
  - Eligible schemes
  - Required documents
  - Application summary

---

### 3.2 Backend API Layer
- Built using FastAPI
- Handles:
  - User requests
  - Rule evaluation
  - Document processing
  - Response formatting

---

### 3.3 Eligibility Rule Engine
- JSON-based rule storage
- Deterministic logic evaluation
- Prevents LLM hallucination
- Example rule:

IF income < 200000 AND category == OBC AND student == true  
→ Eligible for XYZ Scholarship

---

### 3.4 Document Verification Module
- OCR extracts:
  - Name
  - Income
  - Certificate validity
- Cross-checks with user profile

---

### 3.5 LLM Explanation Engine
- Used only for:
  - Explaining eligibility
  - Providing user-friendly guidance
- Not used for decision logic

---

## 4. Data Design

### 4.1 Scheme Database Structure

Each scheme contains:
- Scheme Name
- Eligibility Conditions
- Required Documents
- Benefit Amount
- Application Deadline

Stored in structured JSON format.

---

## 5. Security Design

- Encrypted data storage
- Limited session retention
- No permanent storage of sensitive documents (prototype stage)

---

## 6. Scalability Plan

- Modular rule engine
- Cloud deployment (AWS EC2/Lambda)
- Can expand to additional states and schemes

---

## 7. Future Enhancements

- Direct government API integration
- WhatsApp-based access
- Multilingual voice support
- AI-based rejection probability scoring
