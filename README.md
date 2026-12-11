
# 🏥 SmartOPD AI
### Intelligent Hospital OPD Management System

<p align="center">
  <img src="https://img.shields.io/badge/Project-MBA%20Healthcare-blue"/>
  <img src="https://img.shields.io/badge/AI-Google%20Gemini-4285F4"/>
  <img src="https://img.shields.io/badge/Data-Synthetic-green"/>
  <img src="https://img.shields.io/badge/Status-Academic%20Prototype-orange"/>
</p>

## 👨‍🎓 Student Information

| Particulars | Details |
|---|---|
| Student Name | [AARUSHI] |
| Roll Number | [2620983003] |
| Programme | MBA Healthcare & Hospital Management |
| Institution | Chitkara Business School |
| University | Chitkara University |
| Project Guide | [LAVANAYA SRIVASTAV] |
| Academic Year | 2026 |

---

## 📌 1. Project Overview

SmartOPD AI is an AI-enabled hospital Outpatient Department (OPD) management application designed to improve appointment coordination, patient queue management, waiting-time visibility and operational decision-making.

The application is developed as part of an MBA Healthcare & Hospital Management academic project.

It combines conventional hospital workflow automation, data analytics and Google Gemini-powered AI assistance to support patients, receptionists and hospital administrators.

**Hospital Scenario:** Aarogya Multispeciality Hospital (Fictional)

**Dataset:** 500 synthetic OPD visits and 225 scheduled appointments.

## 🏥 2. Healthcare Industry Problem Statement

Hospital OPDs frequently experience:

- Long patient waiting times.
- Unorganised appointment scheduling.
- Patient queue congestion.
- Inefficient coordination between reception and departments.
- Limited real-time visibility of operational performance.
- Difficulty identifying peak patient-load periods.

These challenges can affect patient satisfaction, staff productivity and hospital operational efficiency.

SmartOPD AI proposes a digital solution to support better OPD coordination and data-driven hospital management.

## 🎯 3. Research Aim and Objectives

### Research Aim

To design and develop an AI-enabled OPD management application that supports patient flow management, reduces operational inefficiencies and improves hospital decision-making.

### Research Objectives

1. Analyse patient waiting-time and OPD management challenges.
2. Develop a digital appointment and queue management solution.
3. Monitor seven important hospital OPD performance indicators.
4. Explore AI-assisted operational insights using Google Gemini.
5. Evaluate application functionality using synthetic data and structured testing.

## 🤖 4. Proposed AI Solution

SmartOPD AI integrates three functional interfaces:

| Interface | Main Purpose |
|---|---|
| 🧑 Patient Assistant | Appointment guidance, token status and waiting-time information |
| 🧾 Receptionist Dashboard | Patient registration, appointment coordination and queue management |
| 📊 Administrator Dashboard | KPI monitoring, department analysis and AI-assisted recommendations |

## ✨ 5. Application Features

### 🧑 Patient Assistant
- Appointment assistance.
- Registration guidance.
- Token status information.
- Estimated waiting-time display.
- Multilingual administrative assistance.

### 🧾 Receptionist Dashboard
- Synthetic patient registration.
- Appointment management.
- Token generation and tracking.
- Queue status updates.
- Department-wise patient monitoring.

### 📊 Hospital Administrator Dashboard
- Seven KPI monitoring.
- Department-wise OPD analysis.
- Interactive charts.
- Patient-volume analysis.
- Congestion alerts.
- AI-assisted operational recommendations.

*Only include features that are actually implemented in the application.*

## 👥 6. Target Users

| User | Application Benefits |
|---|---|
| Patients | Easier appointment and queue information |
| Receptionists | Improved registration and queue coordination |
| Hospital Administrators | Operational performance monitoring |
| Hospital Operations Managers | Data-driven decision support |

## 🏗️ 7. Application Architecture

Proposed high-level architecture:

```text
             SMARTOPD AI
                  |
        ---------------------
        |         |         |
     Patient  Receptionist  Admin
    Assistant  Dashboard   Dashboard
        |         |         |
        ---------------------
                  |
          Application Logic
                  |
        ---------------------
        |         |         |
     Synthetic  KPI       Gemini
      Dataset  Engine       AI
        |         |         |
        ---------------------
                  |
          Dashboard Results
```

*Update this architecture to match the actual source code and implemented integrations.*

## 💻 8. Technologies Used

| Technology | Purpose |
|---|---|
| Google AI Studio | AI-assisted application development |
| React | [Verify actual frontend framework] |
| JavaScript / TypeScript | [Verify actual language] |
| Google Gemini API | AI-powered assistance, if implemented |
| HTML and CSS | User interface, if used |
| CSV / Excel | Synthetic dataset integration |
| GitHub | Source code and portfolio management |

*The technology stack must be verified against the actual project source code.*

## 📂 9. Synthetic Dataset Description

The project uses a hypothetical hospital dataset.

| Dataset | Records |
|---|---:|
| OPD Visits | 500 |
| Scheduled Appointments | 225 |
| Hospital | Aarogya Multispeciality Hospital |
| Data Type | Synthetic |
| Purpose | Application development and testing |

The dataset is designed for academic analysis and demonstration.

No real patient records should be used.

## 📈 10. Seven Hospital Management KPIs

| No. | KPI | Management Purpose |
|---|---|---|
| 1 | Total OPD Visits | Measure patient volume |
| 2 | Average Waiting Time | Monitor patient delays |
| 3 | Average Consultation Time | Understand consultation duration |
| 4 | Appointment Attendance Rate | Measure appointment adherence |
| 5 | No-Show Rate | Identify missed appointments |
| 6 | Department-wise Patient Volume | Monitor departmental workload |
| 7 | OPD Throughput | Measure operational capacity |

*All KPI formulas and definitions should be documented and checked against the actual application.*

## 🖼️ 11. Application Screenshots

Add screenshots of your actual working application here.

### Patient Assistant
![Patient Assistant](screenshots/patient-assistant.png)

### Receptionist Dashboard
![Receptionist Dashboard](screenshots/receptionist-dashboard.png)

### Administrator Dashboard
![Administrator Dashboard](screenshots/admin-dashboard.png)

*Replace the image paths with actual screenshot files.*

## ⚙️ 12. Installation and Execution Instructions

### Prerequisites

- Node.js and npm, if required by the actual project.
- Google AI Studio project access.
- Google Gemini API key, if Gemini integration is implemented.
- Git.

### Installation

```bash
# Clone the repository
git clone [https://github.com/Aarushi3003/SmartOPD-AI-Hospital-Management/new/main?filename=README.md]

# Navigate to project folder
cd SmartOPD-AI

# Install dependencies
npm install

# Start development server
npm run dev
```

*These commands are applicable only if the generated project uses a compatible Node.js setup. Follow the actual package.json scripts.*

### Environment Configuration

Create a `.env` file if required:

```env
GEMINI_API_KEY=your_api_key_here
```

Never upload your actual API key to GitHub.

## 🌐 13. Live Application Link

**Live Demo:** [Add your deployed application URL]

**GitHub Repository:** [https://github.com/Aarushi3003/SmartOPD-AI-Hospital-Management/new/main?filename=README.md]

Deployment status: [Not deployed / Deployed]

## 🧪 14. Application Testing Questions

Use the following five questions to evaluate the application.

| No. | Testing Question | Expected Behaviour |
|---|---|---|
| 1 | Can a patient check appointment and token information? | Correct appointment and token information |
| 2 | Can the receptionist register a synthetic patient? | Patient record is saved correctly |
| 3 | Does the administrator dashboard display all seven KPIs? | KPIs match independently calculated values |
| 4 | Can the application identify department-wise congestion? | Correct department analysis |
| 5 | Can Gemini answer administrative OPD questions? | Relevant responses grounded in available data |

## 📋 15. Actual Testing Results

| Test | Result | Remarks |
|---|---|---|
| Patient Assistant | [Pending] | [Add actual observation] |
| Receptionist Dashboard | [Pending] | [Add actual observation] |
| KPI Calculations | [Pending] | [Add actual observation] |
| Department Analytics | [Pending] | [Add actual observation] |
| Gemini AI Assistant | [Pending] | [Add actual observation] |

**Note:** Testing results will be updated after actual application testing. No unverified pass results are reported.

## 🛡️ 16. Responsible AI and Ethical Considerations

SmartOPD AI follows responsible AI principles:

- Uses synthetic data for academic demonstration.
- Does not require confidential patient information.
- Does not provide clinical diagnosis.
- Does not prescribe medication.
- Does not make autonomous clinical decisions.
- Keeps human oversight in operational decisions.
- Requires secure API key management.
- Recognises the possibility of inaccurate AI-generated responses.

## 📊 17. Business Impact and Potential Benefits

The proposed application may support:

- Better patient queue visibility.
- Improved appointment coordination.
- Identification of OPD congestion.
- More informed hospital resource planning.
- Improved monitoring of waiting-time performance.
- Faster access to operational summaries.

These are expected benefits, not proven outcomes. Actual impact requires validation through a controlled hospital pilot.

## ⚠️ 18. Project Limitations

- The application uses synthetic rather than real hospital data.
- The hospital scenario is fictional.
- AI-generated recommendations require human verification.
- Performance in real hospital environments has not been established.
- Actual hospital system integrations may not be available.
- The application is not validated for clinical use.

## 🚀 19. Future Scope

Potential future improvements include:

1. Integration with Hospital Information Systems (HIS).
2. Real-time appointment management.
3. WhatsApp appointment notifications.
4. Advanced patient-flow forecasting.
5. Multilingual conversational support.
6. Role-based authentication.
7. Secure database integration.
8. More advanced operational analytics.

## 🧠 20. Skills Demonstrated

- Healthcare Operations Management.
- OPD Process Analysis.
- AI-Assisted Application Development.
- Prompt Engineering.
- Google Gemini AI Integration.
- Healthcare Data Analytics.
- KPI Design and Evaluation.
- Responsible AI Principles.
- UI/UX Design.
- Technical Documentation.
- GitHub Portfolio Development.

## 📚 21. Research References

Add the original research sources used in your academic project.

Suggested references:

- World Health Organization (WHO) – Ethics and Governance of Artificial Intelligence for Health.
- Ministry of Health and Family Welfare, Government of India.
- National Health Authority (NHA) – Ayushman Bharat Digital Mission.
- NITI Aayog – National Strategy for Artificial Intelligence.
- Peer-reviewed research on OPD patient flow and waiting-time management.

Add complete APA 7 references and source URLs after verifying the original publications.

## 👨‍💻 22. Author and Contact Details

**Student:** [AARUSHI]

**Programme:** MBA Healthcare & Hospital Management

**Institution:** Chitkara Business School, Chitkara University

**Email:** [draarushi30@gmail.com]

**LinkedIn:** [https://www.linkedin.com/in/dr-aarushi-rajput-40302b2b4?utm_source=share_via&utm_content=profile&utm_medium=member_android]

**GitHub:** [https://github.com/Aarushi3003/SmartOPD-AI-Hospital-Management/new/main?filename=README.md]

---

## ⚖️ Academic Disclaimer

SmartOPD AI is an academic prototype developed as part of an MBA Healthcare & Hospital Management project.

It uses synthetic data for demonstration, experimentation and educational evaluation.

It is not intended for clinical diagnosis, medical treatment, real patient data processing or direct deployment in operational hospital environments.

All AI-generated outputs require appropriate human review and verification.

---

⭐ **SmartOPD AI – Making Hospital OPD Management Smarter Through Responsible AI.**
