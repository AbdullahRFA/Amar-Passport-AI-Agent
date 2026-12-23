# 🇧🇩 Amar Passport AI Agent
### Multi-Agent AI System for Bangladesh E-Passport Readiness Assessment

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/AI%20Framework-CrewAI-orange)
![Google Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?logo=google)
![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Project-Completed-success)

**Amar Passport** is an AI-powered, multi-agent system designed to help applicants assess their readiness for a Bangladesh e-Passport application.

The system uses multiple specialized AI agents, powered by CrewAI and Google Gemini, to evaluate applicant eligibility, calculate passport fees, generate personalized document checklists, and produce a bilingual (English and Bangla) Passport Readiness Report.

It also includes an official website scraping attempt with a local knowledge-base fallback mechanism to maintain system functionality when the external website is unavailable.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [AI Agent Architecture](#-ai-agent-architecture)
- [Technology Stack](#-technology-stack)
- [System Workflow](#-system-workflow)
- [Local Knowledge Base](#-local-knowledge-base)
- [Web Scraping and Fallback Mechanism](#-web-scraping-and-fallback-mechanism)
- [Policy Validation and Testing](#-policy-validation-and-testing)
- [Sample Output](#-sample-output)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [How to Run](#-how-to-run)
- [Limitations](#-limitations)
- [Future Improvements](#-future-improvements)
- [Disclaimer](#-disclaimer)
- [Author](#-author)

---
## Project Demonstration

### Watch the Full Video

[![AI-Powered LinkedIn Post Generator - Watch Demo](https://img.youtube.com/vi/LWscgN9rXfk/maxresdefault.jpg)](https://www.youtube.com/watch?v=LWscgN9rXfk)

**[▶ Watch the Project Demonstration on YouTube](https://youtu.be/LWscgN9rXfk)**
---

## 🎯 Project Overview

Applying for a passport involves several important considerations:

- Determining eligibility based on the applicant's age.
- Understanding the permitted passport validity and page count.
- Identifying acceptable identification documents.
- Calculating the applicable passport fee.
- Preparing the required supporting documents.
- Understanding delivery options and processing timelines.

Applicants may find it difficult to identify all these requirements in one place.

**Amar Passport** addresses this problem through a collaborative multi-agent AI architecture.

Instead of relying on a single general-purpose AI agent, the system assigns different responsibilities to specialized agents. Each agent focuses on a specific part of the passport application readiness process.

The final agent combines their results into a structured report in both English and Bangla.

---

## ❗ Problem Statement

Applicants may make mistakes when selecting passport validity, choosing passport pages, identifying required documents, or estimating fees.

For example, a 15-year-old applicant requesting a 10-year passport should be flagged because the project's supplied policy database permits only a 5-year passport for applicants under 18.

A reliable readiness assistant should:

1. Evaluate the applicant's information against predefined policy rules.
2. Prevent invalid applications from proceeding to fee calculation.
3. Generate personalized document requirements.
4. Avoid assuming that documents have already been prepared.
5. Continue working when an external information source is unavailable.
6. Explain the results in a language applicants can understand.

---


## 🎯 Project Objectives

The primary objectives are:

- Build a multi-agent AI system using CrewAI.
- Integrate Google Gemini as the language model.
- Implement age-based passport eligibility assessment.
- Calculate fees using a structured local database.
- Generate applicant-specific document checklists.
- Implement website scraping with a local fallback mechanism.
- Validate agent decisions using Python-based rules.
- Generate a complete English and Bangla readiness report.
- Test invalid and corrected applicant scenarios.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| Multi-Agent Architecture | Four specialized AI agents collaborate through CrewAI. |
| Applicant Profiling | Collects personal and application-related information. |
| Policy Assessment | Evaluates age, validity, page count and identification requirements. |
| Automated Fee Calculation | Calculates fees using passport configuration and delivery type. |
| VAT Handling | Recognizes that the supplied fee values already include 15% VAT. |
| Document Checklist | Generates personalized document requirements. |
| Readiness Tracking | Marks documents as `NOT CONFIRMED` until explicitly verified. |
| Web Scraping | Attempts to retrieve information from the official e-Passport fee page. |
| Local Fallback | Uses the local database when website access or extraction fails. |
| Automated Testing | Tests invalid and corrected applicant scenarios. |
| Bilingual Reporting | Produces structured English and Bangla reports. |

---

## 🏗️ System Architecture

The project follows a sequential multi-agent architecture.

Each agent receives the information it needs from the applicant profile, local knowledge base, and preceding task outputs.

### High-Level Architecture

```mermaid
flowchart TD
    A["Applicant Input"] --> B["Input Validation"]
    B --> C["Applicant Profile"]

    D["Official e-Passport Website"] --> E["Fee Scraper"]
    E --> F{"Scraping Successful?"}

    F -->|Yes| G["Scraped Data Status"]
    F -->|No| H["Local Database Fallback"]

    C --> I["Policy Guardian"]
    I --> J["Eligibility Assessment"]

    J --> K["Fee Calculator"]
    H --> K
    G --> K

    J --> L["Document Architect"]
    K --> M["Final Report Agent"]
    L --> M

    M --> N["English & Bangla Report"]
    N --> O["Final Readiness Assessment"]
```

### Architecture Explanation

1. **Applicant Input:** Collects the applicant's information.
2. **Input Validation:** Checks whether the provided information has valid formats and values.
3. **Policy Guardian:** Evaluates passport eligibility.
4. **Fee Calculator:** Calculates the fee only when the applicant is eligible.
5. **Document Architect:** Identifies required, conditional, and missing documents.
6. **Final Report Agent:** Combines the results into a bilingual report.
7. **Scraping and Fallback:** Attempts to access the official fee page and records whether local fallback is required.

The CrewAI tasks execute sequentially using `Process.sequential`.

---

## 🤖 AI Agent Architecture

The system contains four specialized AI agents.

### 1. Policy Guardian

**Role:** Bangladesh Passport Policy Expert

**Primary responsibility:** Evaluate whether the applicant meets the passport eligibility requirements defined in the supplied policy database.

**Responsibilities:**

- Determine the applicant's age category.
- Identify permitted passport validity.
- Check permitted passport page count.
- Determine the required identification document.
- Check parent NID requirements for minors.
- Identify policy violations.
- Recommend corrections when an application is not eligible.

**Example:**

| Applicant Age | Requested Validity | Assessment |
|---|---|---|
| 26 | 10 years | ELIGIBLE |
| 15 | 10 years | NOT READY |
| 15 | 5 years | ELIGIBLE |

The Policy Guardian uses the supplied policy database as its primary source of rules.

### 2. Fee Calculator

**Role:** Bangladesh E-Passport Fee Calculation Expert

**Primary responsibility:** Calculate the passport application fee based on the applicant's permitted configuration.

**Responsibilities:**

- Read the applicant's passport page selection.
- Check passport validity.
- Identify the selected delivery type.
- Retrieve the corresponding fee.
- Identify whether VAT is included.
- Block fee calculation when policy eligibility fails.

**Fee calculation logic:**

```python
if policy_report.get("eligibility_status") != "ELIGIBLE":
    return {
        "calculation_status": "BLOCKED",
        "message": "Fee calculation blocked because the applicant is NOT READY.",
        "total_fee": None
    }
```

If the applicant is eligible, the system retrieves the corresponding amount from the local database.

**Important:** The supplied fee values already include 15% VAT. The system does not add VAT a second time.

### 3. Document Architect

**Role:** Bangladesh E-Passport Document Checklist Specialist

**Primary responsibility:** Generate a personalized checklist based on the applicant's profile.

**Responsibilities:**

- Identify common application documents.
- Determine age-specific identification requirements.
- Check parent NID requirements for minors.
- Identify government employee GO/NOC requirements.
- Consider professional supporting documents.
- Identify reissue or lost-passport documents.
- Include supporting documents for applicable name changes.
- Track document readiness.

**Document readiness statuses:**

| Status | Meaning |
|---|---|
| NOT CONFIRMED | The applicant has not confirmed preparation. |
| READY | The applicant has explicitly confirmed preparation. |
| MISSING | A required document is known to be unavailable. |

The current implementation initializes every required document as `NOT CONFIRMED` to avoid incorrectly assuming that documents have been prepared.

### 4. Final Report Agent

**Role:** Bangladesh Passport Readiness Report Specialist

**Primary responsibility:** Generate the final bilingual readiness report.

**Responsibilities:**

- Combine policy assessment results.
- Include the fee calculation.
- Present document requirements and readiness statuses.
- Explain the data source used for fee information.
- Highlight policy violations.
- Provide recommendations based on applicant urgency.
- Generate the complete report in English and Bangla.

The final report includes:

1. Applicant Information
2. Policy Assessment
3. Passport Fee Calculation
4. Document Checklist
5. Recommendations
6. বাংলা প্রতিবেদন

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| CrewAI | Multi-agent orchestration |
| Google Gemini | Large Language Model |
| Google Colab | Development and execution environment |
| Requests | HTTP requests for website access |
| BeautifulSoup | HTML parsing |
| Regular Expressions | Extracting fee-like values from webpage text |
| JSON | Structured data exchange |
| Python Assertions | Automated validation and testing |

### AI Model

The project uses the Gemini model configured through CrewAI:

```python
llm = LLM(
    model="gemini/gemini-3.5-flash-lite",
    api_key=GEMINI_API_KEY,
    temperature=0.1
)
```

A low temperature is used to encourage consistent and focused outputs.

---

## 🔄 System Workflow

The system follows these major stages.

### Stage 1: Applicant Profile Collection

The system collects:

- Applicant name
- Age
- Profession
- Passport page count
- Requested validity
- Delivery type
- NID availability
- Birth registration availability
- Parent NID availability
- Government employee status
- GO/NOC availability
- Application type
- Name change information
- Urgency or special requirements

### Stage 2: Input Validation

Python validates the input structure and basic values before the AI workflow begins.

Examples include:

- Age must be between 0 and 120.
- Passport pages must be supported.
- Validity must be supported.
- Delivery type must be valid.
- Application type must be recognized.

Input validation and policy eligibility are treated as separate checks.

### Stage 3: Policy Assessment

The Policy Guardian evaluates the applicant against the local policy database.

Python-generated policy evidence is also used to validate the agent's decision.

### Stage 4: Fee Calculation

The Fee Calculator receives the policy assessment as task context.

If the applicant is not eligible, fee calculation is blocked.

Otherwise, the system retrieves the applicable amount from the local fee database.

### Stage 5: Document Checklist Generation

The Document Architect evaluates the applicant profile and generates a personalized checklist.

The readiness tracker initializes documents as `NOT CONFIRMED`.

### Stage 6: Final Report Generation

The Final Report Agent receives the previous task outputs and prepares the English and Bangla report.

### Stage 7: Automated Validation

Python assertions verify the expected results for the main applicant and minor applicant scenarios.

---

## 🗄️ Local Knowledge Base

The project contains a structured Python dictionary named `passport_database`.

It stores the policy and fee information used by the agents.

### Database Categories

```python
passport_database = {
    "fees_2026": {},
    "age_policy": {},
    "required_docs": {},
    "special_conditions": {},
    "delivery_turnaround": {},
    "metadata": {}
}
```

### Fee Database

The supplied local fee configuration contains:

| Passport Pages | Validity | Regular (BDT) | Express (BDT) | Super Express (BDT) |
|---|---|---:|---:|---:|
| 48 | 5 years | 4,025 | 6,325 | 8,625 |
| 48 | 10 years | 5,750 | 8,050 | 10,350 |
| 64 | 5 years | 6,325 | 8,625 | 12,075 |
| 64 | 10 years | 8,050 | 10,350 | 13,800 |

All amounts above are the values supplied in the project's local assignment database. They are configured as VAT-inclusive amounts.

### Age-Based Policy Configuration

The local policy database defines:

| Age Category | Permitted Validity | Permitted Pages | Identification |
|---|---|---|---|
| Under 18 | 5 years | 48 pages | English Online Birth Registration Certificate |
| 18–20 | 5 or 10 years | 48 or 64 pages | NID or English Online Birth Registration Certificate |
| 21 and above | 5 or 10 years | 48 or 64 pages | NID |

For minor applicants, parent NID information is also required in the supplied database.

### Document Database

The local knowledge base contains document categories for:

- Common application documents
- Adult applicants
- Minor applicants
- Children under six
- Government employees
- Private-sector applicants
- Technical professionals
- Passport reissue
- Lost passports
- Name changes
- Adoption or guardianship

This structure allows the Document Architect to generate applicant-specific checklists.

---

## 🌐 Web Scraping and Fallback Mechanism

The project attempts to access the official Bangladesh e-Passport fee page:

**Official URL:**  
https://www.epassport.gov.bd/instructions/passport-fees

The scraper uses:

- `requests` to access the webpage.
- `BeautifulSoup` to extract page text.
- Regular expressions to identify fee-like values.
- A comparison against the fee amounts in the local database.

### Fallback Logic

```mermaid
flowchart TD
    A["Start Scraping"] --> B["Request Official Fee Page"]
    B --> C{"HTTP Request Successful?"}
    C -->|No| E["Activate Local Database Fallback"]
    C -->|Yes| D["Extract Fee Values"]
    D --> F{"Expected Values Found?"}
    F -->|Yes| G["Record Scraping Success"]
    F -->|No| E
    E --> H["Use Local Fee Database"]
    G --> I["Continue Workflow"]
    H --> I
```

### Actual Test Result

During project execution, the official website returned:

```text
403 Client Error: Forbidden
```

The system handled the error and returned:

```json
{
    "scraping_status": "FALLBACK",
    "data_source": "Local Passport Database",
    "fees_verified_against_local_database": false
}
```

This demonstrates that the workflow can continue even when automated website access fails.

**Important technical distinction:** The scraper currently performs a basic fee-value presence check. It does not reconstruct or independently validate the complete official fee table. A successful HTTP request alone does not establish that the local database is current.

---

## 🧪 Policy Validation and Testing

The project includes automated tests for important applicant scenarios.

### Test Case 1: Adult Applicant

**Input:**

```json
{
    "name": "Abdullah Nazmus-Sakib",
    "age": 26,
    "profession": "Student",
    "passport_pages": "64_pages",
    "requested_validity": "10_years",
    "delivery_type": "regular",
    "has_nid": true
}
```

**Expected result:**

| Test | Expected Result |
|---|---|
| Policy Assessment | ELIGIBLE |
| Fee Calculation | SUCCESS |
| Total Fee | BDT 8,050 |
| VAT | Included |
| Document Tracking | NOT CONFIRMED |

**Result:** PASSED

### Test Case 2: Minor Applicant with Invalid Validity

**Input:**

```json
{
    "name": "Test Minor Applicant",
    "age": 15,
    "passport_pages": "48_pages",
    "requested_validity": "10_years",
    "delivery_type": "regular",
    "has_birth_registration": true,
    "has_parent_nid": true
}
```

**Expected result:**

| Test | Expected Result |
|---|---|
| Policy Assessment | NOT READY |
| Policy Flag | 10-year validity not permitted |
| Fee Calculation | BLOCKED |

**Result:** PASSED

### Test Case 3: Corrected Minor Applicant

The same minor applicant changes the requested validity from 10 years to 5 years.

**Expected result:**

| Test | Expected Result |
|---|---|
| Policy Assessment | ELIGIBLE |
| Passport Validity | 5 years |
| Passport Pages | 48 pages |
| Fee Calculation | SUCCESS |
| Total Fee | BDT 4,025 |
| VAT | Included |

**Result:** PASSED

### Final Automated Validation

The final validation cell checks:

- Main applicant policy assessment.
- Main applicant fee calculation.
- Document readiness tracking.
- Invalid minor application.
- Corrected minor application.
- Website scraping fallback.
- Final bilingual report generation.

**Final validation output:**

```text
AMAR PASSPORT - FINAL VALIDATION

Main applicant assessment: PASSED
Main applicant fee calculation: PASSED
Document readiness tracking: PASSED
Invalid minor application test: PASSED
Corrected minor application test: PASSED
Website scraping fallback: PASSED
Final bilingual report generation: PASSED

ALL PROJECT VALIDATION CHECKS PASSED!
```

---

## 📄 Sample Output

The final report generated for the main applicant contains:

### Applicant Summary

| Parameter | Result |
|---|---|
| Applicant | Abdullah Nazmus-Sakib |
| Age | 26 |
| Profession | Student |
| Eligibility | ELIGIBLE |
| Passport | 64 pages |
| Validity | 10 years |
| Delivery | Regular |
| Total Fee | BDT 8,050 |
| VAT | 15% included |

### Document Readiness

| Document | Status |
|---|---|
| Printed Application Form | NOT CONFIRMED |
| Printed Application Summary | NOT CONFIRMED |
| Original Identification Document | NOT CONFIRMED |
| Payment Slip | NOT CONFIRMED |
| NID Card | NOT CONFIRMED |

The complete output also includes recommendations and a Bangla report.

---

## 📁 Project Structure

The project is developed as a Google Colab notebook.

```text
Amar-Passport-AI-Agent/
│
├── Amar_Passport_AI_Agent.ipynb
│
└── README.md
```

### Notebook Sections

The notebook is organized into the following logical sections:

1. Environment Setup and Dependencies
2. Local Passport Knowledge Base
3. Applicant Input and Validation
4. Policy Guardian Agent
5. Fee Calculator Agent
6. Document Architect Agent
7. Final Report Agent
8. Complete Multi-Agent Workflow
9. Document Readiness Tracking
10. Minor Applicant Policy Testing
11. Website Scraping and Local Fallback
12. Final Report Generation
13. Automated Project Validation

---

## ⚙️ Installation and Setup

### Prerequisites

- A Google account.
- Google Colab access.
- A Google Gemini API key.
- Internet access for installing dependencies and attempting website access.

### Step 1: Open Google Colab

Create a new notebook named:

```text
Amar_Passport_AI_Agent.ipynb
```

### Step 2: Install Dependencies

Run:

```python
!pip install -q crewai requests beautifulsoup4
```

### Step 3: Configure Gemini API Key

Add your Gemini API key to Google Colab Secrets.

Use the secret name:

```text
GEMINI_API_KEY
```

Then run:

```python
from google.colab import userdata
import os

GEMINI_API_KEY = userdata.get("GEMINI_API_KEY")

if not GEMINI_API_KEY:
    raise ValueError("GEMINI_API_KEY is missing!")

os.environ["GEMINI_API_KEY"] = GEMINI_API_KEY

print("Gemini API configured successfully!")
```

### Step 4: Import Required Libraries

```python
from crewai import Agent, Task, Crew, Process, LLM

import json
import os
from datetime import datetime
```

### Step 5: Configure Gemini

```python
llm = LLM(
    model="gemini/gemini-3.5-flash-lite",
    api_key=GEMINI_API_KEY,
    temperature=0.1
)
```

### Step 6: Run the Notebook

Execute the notebook cells in order, beginning with environment setup and ending with final automated validation.

**Note:** The model identifier and dependency versions may need updating if the provider changes its available models or APIs.

---

## ▶️ How to Run

1. Open the Google Colab notebook.
2. Configure the Gemini API key in Colab Secrets.
3. Run the installation and import cells.
4. Initialize the local passport database.
5. Provide the applicant profile.
6. Execute the Policy Guardian assessment.
7. Run the Fee Calculator.
8. Generate the document checklist.
9. Execute the final report workflow.
10. Review the English and Bangla readiness report.
11. Run the minor applicant tests.
12. Run the scraping fallback test.
13. Execute the final automated validation cell.

---

## ⚠️ Limitations

Although the system successfully completes the implemented test scenarios, several limitations should be considered.

### 1. Local Database Dependency

The system relies on a manually maintained local policy and fee database.

If government rules or fees change, the database must be updated.

### 2. Website Access Restrictions

The official e-Passport website returned HTTP 403 during the project's scraping attempt.

Consequently, the fee values used in the demonstrated run came from the local database and were not verified against the live website.

### 3. Rule-Based Validation

Python-based checks validate important policy decisions and fee calculations. However, the system does not replace official government verification.

### 4. Document Readiness

The current implementation marks documents as `NOT CONFIRMED` by default. It does not independently verify whether a physical document exists or is authentic.

### 5. Processing Time

Delivery timelines and service availability may change. The system should not guarantee a passport delivery date based solely on its local database.

### 6. AI-Generated Explanations

The language model generates explanations and recommendations. Its output should be checked against the structured evidence and policy rules.

---

## 🚀 Future Improvements

Potential improvements include:

- Integrate a reliable official data retrieval mechanism.
- Add an administrator interface for updating passport policies and fees.
- Implement a database using PostgreSQL or MongoDB.
- Add a web-based applicant interface.
- Support PDF export of the readiness report.
- Introduce interactive document readiness confirmation.
- Add document upload and OCR-based extraction.
- Improve Bangla language quality and formatting.
- Add automated regression tests for additional age groups and application types.
- Add source timestamps and policy version tracking.
- Implement stronger validation of agent outputs against structured Python evidence.

---

## ⚖️ Disclaimer

**Amar Passport is an educational AI project and is not an official Bangladesh government service.**

The project provides preliminary passport readiness assessments using its supplied local policy and fee database.

The fee values and policy rules should be independently verified with the Bangladesh Department of Immigration and Passports and the official e-Passport portal before making real application or payment decisions.

Official website:

https://www.epassport.gov.bd/

The system does not submit passport applications, process payments, verify physical documents, or guarantee passport issuance or delivery.

---

## 👨‍💻 Author

**Abdullah Nazmus-Sakib**

Computer Science and Engineering Graduate  
Jahangirnagar University

**Interests:** Artificial Intelligence, Multi-Agent Systems, Software Engineering, and AI-powered Applications.

- GitHub: [AbdullahRFA](https://github.com/AbdullahRFA)
- LinkedIn: [Abdullah Nazmus-Sakib](https://www.linkedin.com/in/abdullahrfa/)

---

## ⭐ Acknowledgement

This project was developed as a practical implementation of multi-agent AI systems, demonstrating how specialized AI agents can collaborate with structured Python logic, local knowledge bases, and external data sources to solve a real-world information and decision-support problem.

**Built with Python, CrewAI, and Google Gemini.**
