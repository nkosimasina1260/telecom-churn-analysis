# telecom-churn-analysis
Telecom analysis 
# Mine Site Regulatory Compliance & Document Audit Tracker

## 📌 Project Overview
In the mining industry, regulatory non-compliance results in immediate operational shutdowns, severe financial penalties, and compromised worker safety. This project acts as a prototype for a **Document Management & Compliance Tracking System**. 

As a Business Analyst, I mapped out the business logic required to automatically audit personnel certifications (e.g., Medical Fitness, Blasting Licenses) and heavy machinery documentation (e.g., Statutory Inspections) to isolate critical compliance gaps before they cause a stoppage.

---

## 📊 Business Case & Value Proposition
* **Problem Statement:** Manual tracking of thousands of certification records across varying sites leads to overlooked expiration dates and missing paperwork, exposing the company to regulatory breaches.
* **Proposed Solution:** Establish a centralized digital ledger system with an automated audit framework that categorizes document statuses in real-time based on regulatory deadlines.
* **Operational Impact:** Allows Health, Safety, and Environment (HSE) officers to instantly identify and resolve documentation gaps, maintaining a 100% audit-ready stance.

---

## 📑 Business Analysis Artifacts

### 1. User Stories (Agile Framework)
* **As a** Mine Site Safety Manager,
* **I want** an automated daily dashboard detailing missing or expired worker certifications,
* **So that** I can suspend non-compliant workers from active zones before statutory safety breaches occur.

### 2. Core Functional Requirements (FR)
* **FR-01:** The system MUST cross-reference each asset category against its mandatory document matrix.
* **FR-02:** The system MUST flag an asset as `CRITICAL: Expired Document` if the current date exceeds the record's expiry field.
* **FR-03:** The system MUST flag an asset as `WARNING` if a document is set to expire within 30 calendar days, triggering an automated renewal notice workflow.

---

## 🛠️ Tech Tooling & Execution
* **Language:** Python 3.x
* **Core Libraries:** Pandas (Data transformation & manipulation), Datetime (Temporal calculation rules)

### How to Run Locally:
1. Run the compliance engine via your terminal:
   ```bash
   python mine_compliance_tracker.py
