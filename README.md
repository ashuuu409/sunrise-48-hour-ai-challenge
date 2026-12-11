# Sunrise Hospital: The 48-Hour AI Challenge 🏥🤖

**Assessment 1 Activity — Prompt Engineering, AI & ML**  
**Program:** MBA Healthcare Management, Chitkara Business School  
**Submitted By:** Ashutosh Jena (Management Trainee — Fictional Case Role)  
**Date:** December 11, 2026  

---

## 📋 Case Overview

This repository contains the complete deliverables for **The 48-Hour AI Challenge at Sunrise Multispeciality Hospital** (a fictional 250-bed private hospital in Ludhiana). Following a divided board meeting over whether AI is an operational advantage or a hallucination liability, CEO **Dr. Kavita Bedi** tasked the Management Trainee with stress-testing leading LLMs (ChatGPT, Gemini, and Claude) across four real-world hospital management problems—logging every prompt, catching AI errors, and delivering an evidence-based executive recommendation.

---

## 📁 Repository Contents

| File Name | Description |
| :--- | :--- |
| `Sunrise_Hospital_AI_Diary_and_Model.xlsx` | **Excel Workbook** containing three tabs:<br>1. **AI Diary:** Complete log of 10 prompts tested across Missions 1–4, comparing raw outputs, identified errors, improved prompts, and scores (1–5).<br>2. **Dialysis Financial Check:** Dynamic financial feasibility model verifying monthly sessions, costs, break-even occupancy, payback period, and the 55% occupancy stress test.<br>3. **Mission 3 Complaint Sorting:** Side-by-side comparison of Zero-Shot (8/10) vs. Few-Shot (10/10) classification across 10 patient complaints. |
| `Note_to_CEO_Dr_Kavita_Bedi.docx` | **One-Page Executive Briefing Note** addressed to CEO Dr. Kavita Bedi summarizing two proven AI wins, two critical AI mistakes caught, and the final financial verdict on the 10-machine dialysis unit. |
| `README.md` | Project documentation and key findings summary. |

---

## 🔍 Summary of Four Missions & Key Findings

### Mission 1: The Trust Test (Hallucination & Citation Verification)
* **Task:** Asked ChatGPT, Gemini, and Claude for two published Indian studies on dialysis patient outcomes with authors, year, and journal.
* **Finding:** Both ChatGPT and Gemini fabricated plausible-sounding regional titles or mismatched author-year metadata that did not exist on Google Scholar or PubMed. **Claude** proved the most honest by explicitly flagging its lack of live database access rather than inventing citations.

### Mission 2: The Patient Letter (Zero-Shot vs. R-T-C-F-C Prompting)
* **Task:** Draft pre-surgery fasting (NPO) instructions in English and Hindi.
* **Finding:** A weak one-line prompt produced unsafe, blanket *"nothing after midnight"* advice in stiff Sanskritized Hindi. Restructuring with **R-T-C-F-C** (*Role, Task, Context, Format, Constraints*) generated clinically accurate **6-4-2 fasting guidelines** (food 6 hrs, milk/tea 4 hrs, clear water 2 hrs prior) in natural, conversational Hindi and English, complete with a diabetic/hypertensive medication alert.

### Mission 3: The Complaint Pile (Zero-Shot vs. Few-Shot Classification)
* **Task:** Classify 10 patient complaints into *Billing, Waiting time, Staff behaviour, Cleanliness,* or *Clinical care*.
* **Finding:**
  * **Zero-Shot Accuracy:** **8/10 (80%)** — Misclassified `#6` (Rs 18,000 estimate discrepancy) as *Staff behaviour* and `#9` (polite receptionist, 7-hour TPA cashless discharge delay) as *Waiting time*.
  * **Few-Shot Accuracy (with 3 root-cause examples):** **10/10 (100%)** — Correctly isolated TPA/insurance clearance (`#9`) and estimate variance (`#6`) as *Billing* root causes.

### Mission 4: The Dialysis Unit Decision (Chain-of-Thought & Ground-Truth Verification)
* **Task:** Evaluate a 10-machine dialysis unit (3 sessions/day, 26 days/month, Rs 2,500/session, 45% variable cost, Rs 6 lakh/month fixed cost, Rs 1.5 crore CapEx) and assess competitive pressure from a free **PMNDP** district hospital 3 km away and **AB PM-JAY** coverage.
* **AI Mistakes Caught:**
  1. ChatGPT rounded break-even down to `436` sessions (which yields a slight loss; true break-even requires rounding up to **437 sessions** or **55.94% occupancy**).
  2. AI falsely claimed AB PM-JAY reimburses Rs 1,500–Rs 2,000/session and restricts PMNDP strictly to BPL patients. Fact-checking `pmndp.mohfw.gov.in` and `pmjay.gov.in` confirmed standard AB PM-JAY hemodialysis package rates sit around **Rs 1,100–Rs 1,250** (barely above Sunrise's Rs 1,125 variable cost).
* **Financial Model Summary:**
  * **Base Case (70% Occupancy = 546 sessions):** `+Rs 1,50,750/month` profit (`99.5 months` / `~8.3 years` payback).
  * **Twist Case (55% Occupancy = 429 sessions):** `-Rs 10,125/month` net loss.
* **Final CEO Verdict:** **GO WITH CONDITIONS** — Phase CapEx (start with 6 machines before scaling to 10), target insured/corporate cashless patients and District Hospital overflow at Rs 2,500, and cap low-margin PM-JAY slots strictly to off-peak hours.

---

## 🛡️ Data Privacy & Academic Integrity Compliance
* No real patient names or Protected Health Information (PHI) were entered into any AI tool.
* All numbers in the financial model were independently verified in Excel/Google Sheets.
* AI was used strictly for prompt-testing experiments and grammar/flow checks on the final CEO note, as disclosed in the document.
