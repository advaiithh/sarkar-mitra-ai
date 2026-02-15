# Sarkar Mitra – Requirements Document

## 1. Project Overview

Sarkar Mitra is a voice-first AI system that helps citizens identify eligible government schemes, verify required documents, and generate ready-to-submit application forms.

The system aims to improve access to welfare programs by reducing awareness gaps, rejection rates, and dependency on middlemen.

---

## 2. Problem Statement

Many citizens:
- Are unaware of schemes they qualify for
- Struggle to understand eligibility rules
- Face rejection due to minor documentation errors
- Cannot navigate English-heavy portals

Existing systems list schemes but do not assist in decision-making.

---

## 3. Objectives

- Automatically determine eligibility for government schemes
- Explain eligibility in simple local language
- Validate uploaded documents
- Generate pre-filled application forms
- Provide next-step guidance

---

## 4. Functional Requirements

### 4.1 User Profile Collection
- System shall collect:
  - Name
  - Age
  - Gender
  - Income
  - Category
  - Occupation
  - Location
- Support voice and text input

### 4.2 Eligibility Detection
- System shall evaluate structured eligibility rules
- System shall return:
  - Eligible schemes
  - Reason for eligibility
  - Required documents
  - Deadlines

### 4.3 Document Verification
- System shall allow document upload (PDF/Image)
- System shall extract text using OCR
- System shall validate:
  - Name consistency
  - Income threshold
  - Expiry date

### 4.4 Explanation Layer
- System shall explain results in simple language
- System shall avoid generating incorrect eligibility

### 4.5 Application Generation
- System shall generate a pre-filled application summary
- System shall allow download in PDF format

### 4.6 Office Guidance
- System shall provide nearest government office
- System shall show required visit documents

---

## 5. Non-Functional Requirements

- System response time < 5 seconds
- Secure storage of user data
- Scalable to multiple states
- Modular design for adding new schemes

---

## 6. Constraints

- Prototype limited to 15–20 schemes
- Uses structured rule engine (not fully automated government APIs)
- Internet required for deployment

---

## 7. Success Metrics

- Accurate eligibility detection (>95% logical correctness)
- Reduced application errors
- Positive user feedback
