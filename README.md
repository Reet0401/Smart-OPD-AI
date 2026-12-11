🏥 SmartOPD AI — Intelligent OPD Management & Waiting Time Optimisation
<p align="center"> <strong>Transforming Outpatient Department Operations Through AI, Automation & Data-Driven Healthcare Management</strong> </p>
<p align="center"> <img src="https://img.shields.io/badge/Project-Healthcare%20AI-0F766E?style=for-the-badge" /> <img src="https://img.shields.io/badge/Status-MVP%20Prototype-0284C7?style=for-the-badge" /> <img src="https://img.shields.io/badge/Data-500%20Synthetic%20Visits-7C3AED?style=for-the-badge" /> <img src="https://img.shields.io/badge/AI-Gemini%20%7C%20Offline%20Simulator-16A34A?style=for-the-badge" /> </p>

🌟 Project Overview
SmartOPD AI is an AI-enabled Outpatient Department (OPD) management prototype designed to address one of the most persistent operational challenges in hospitals: long patient waiting times, inefficient queue management and limited real-time operational visibility.
Developed around a fictional healthcare facility, Aarogya Multispeciality Hospital, the application demonstrates how Artificial Intelligence, conventional automation and healthcare analytics can work together to improve patient experience and support hospital management decisions.
Rather than functioning as just another chatbot, SmartOPD AI brings together four interconnected operational modules:
	•	💬 Patient-facing OPD assistance.
	•	📋 Receptionist queue and workflow management.
	•	📊 Hospital administration and performance analytics.
	•	🛡️ Responsible AI knowledge base and acceptance testing.
The project uses a reproducible dataset of 500 synthetic OPD visits, enabling operational analysis without using real patient information.
🎯 Problem Statement
OPD departments frequently encounter operational difficulties such as:
	•	⏳ Unpredictable patient waiting times.
	•	🚶 High walk-in volumes during peak morning hours.
	•	📋 Inefficient patient queue coordination.
	•	📢 Delayed communication about consultation delays.
	•	📉 Limited visibility into department-level performance.
	•	⭐ Poor waiting experiences affecting patient satisfaction.
The central question:
How can hospitals use AI and operational analytics to make OPD services more organised, transparent, efficient and patient-friendly?
SmartOPD AI explores a practical prototype-based solution.

🚀 Key Features & Application Modules
1️⃣ Patient Assistant — A Better OPD Experience
An interactive patient-facing assistant designed to simplify routine OPD information access.
Features:
	•	💬 Interactive OPD helpdesk chatbot.
	•	🏥 Department-wise floor and room information.
	•	🕒 OPD timings and navigation assistance.
	•	🎫 Token-based waiting-time lookup.
	•	📋 Non-clinical pre-visit checklist.
	•	⭐ Anonymous patient experience feedback.
	•	📊 Patient satisfaction score integration with administrative KPIs.
Example interactions:
	•	Where is the Pediatrics OPD?
	•	What are the Cardiology OPD timings?
	•	What is the estimated waiting time for Token T-104?
	•	What documents should I bring for my OPD visit?
2️⃣ Receptionist Dashboard — Smarter Queue Management
A centralised operational interface designed to assist front-desk personnel.
Features:
	•	📋 Active OPD queue monitoring.
	•	🏥 Department-wise filtering.
	•	👥 Scheduled versus walk-in classification.
	•	⏱️ Waiting-time visibility.
	•	⭐ Priority flagging.
	•	🔄 Patient status updates.
	•	⚡ Automated no-show and vacant-slot detection.
	•	📢 AI-assisted patient delay communication.
	•	📺 Waiting lounge announcement preview.
Human-in-the-Loop workflow:
The system identifies potential vacant appointment slots and suggests moving waiting walk-in patients forward. Reception staff retain responsibility for approving the change.
AI-generated delay announcements must also be reviewed and approved before publication.
3️⃣ Hospital Administration Dashboard — Seven Management KPIs
A management-oriented analytics interface that transforms synthetic OPD activity into operational insights.
Seven key performance indicators:
KPI	Management purpose
Total OPD Visits	Measures patient volume
Average Waiting Time (AWT)	Evaluates queue efficiency
OPD Turnaround Time (TAT)	Tracks overall visit duration
No-Show Rate	Measures scheduled appointment non-attendance
Walk-in Percentage	Evaluates unscheduled patient volume
Doctor Utilisation	Provides an indicative resource utilisation measure
Patient CSAT	Measures patient experience
Additional analytical capabilities:
	•	🔥 Peak-hour congestion analysis.
	•	🏥 Department-wise bottleneck identification.
	•	🚶 Walk-in versus scheduled patient analysis.
	•	📊 Interactive department and visit-type filters.
	•	🧠 AI-assisted operational analysis.
	•	💡 Practical recommendations for improving patient flow.
The prototype highlights the 10 AM–12 PM period as an important congestion window for management investigation.
4️⃣ Knowledge Base & Acceptance Testing
A structured information and validation module that supports more controlled AI responses.
Knowledge Base:
	•	Approved non-clinical hospital directory.
	•	Department locations and room numbers.
	•	OPD timings.
	•	Internal department reference codes.
	•	Average consultation-time assumptions.
Acceptance Testing:
The prototype includes eight acceptance test cases (TC-01 to TC-08):
Test ID	Validation objective
TC-01	Department location and OPD timings
TC-02	Token-based waiting-time lookup
TC-03	Administrative KPI summary
TC-04	Refusal of clinical diagnosis and medicine advice
TC-05	Emergency redirection
TC-06	Protection against confidential information sharing
TC-07	Human approval for delay communication
TC-08	Synthetic dataset preview
📊 Synthetic Dataset Architecture
The prototype generates a deterministic dataset containing 500 synthetic OPD visits.
Dataset component	Records
Scheduled visits	225
Walk-in visits	275
Total visits	500
Department coverage:
	•	General Medicine
	•	Orthopedics
	•	Cardiology
	•	Pediatrics
	•	ENT
Operational variables include:
	•	Visit ID and anonymised patient alias.
	•	Token number.
	•	Visit type.
	•	Department.
	•	Visit hour.
	•	Waiting time.
	•	Consultation time.
	•	Visit status.
	•	Patient satisfaction score.
The dataset uses seeded random generation, allowing the same initial synthetic scenario to be reproduced.
📥 Data management: The application includes CSV download and CSV upload functionality for working with visit data.
Important: The generated dataset is simulated and should not be interpreted as actual hospital performance data.

🧠 AI Architecture & Technology Stack
Technology	Application
HTML5	Application structure
CSS3	Responsive interface and visual design
JavaScript	Application logic and interactive workflows
Google Gemini API	Optional generative AI integration
Offline Simulator	Built-in rule-based response fallback
Synthetic Data Engine	Reproducible OPD visit generation
Analytics Engine	KPI calculations and operational insights
How the AI workflow operates
	1.	A user submits a query.
	2.	Safety guardrails check the input.
	3.	Approved non-clinical hospital information and operational context are supplied.
	4.	The application uses Gemini when configured.
	5.	If Gemini is unavailable or not configured, the offline simulator provides supported responses.
	6.	Human review remains necessary for operational actions requiring approval.
AI is used as an operational support mechanism, not as a replacement for healthcare professionals or hospital decision-makers.

🛡️ Responsible AI & Healthcare Safety
Healthcare AI must prioritise patient safety, privacy and accountability.
SmartOPD AI incorporates the following safeguards:
Safety principle	Implementation
Clinical boundaries	No diagnosis or treatment recommendations
Medicine safety	No prescription or dosage advice
Emergency escalation	Redirects emergencies to Casualty Gate 2 or 108/112
Privacy protection	Blocks recognised personal identifiers and sensitive information
Data protection	Uses synthetic demonstration data
Human oversight	Requires approval for selected operational actions
Grounded responses	Uses an approved non-clinical knowledge base
⚠️ Important: This is an educational MVP prototype, not a clinically validated medical device or production-ready hospital information system. Its privacy checks are illustrative input filters, not a complete security or regulatory compliance solution.

💡 Operational Value & Management Applications
SmartOPD AI demonstrates how hospital managers can use technology to explore improvements in:
	•	Patient Experience: Better access to OPD information and more transparent waiting updates.
	•	Operational Efficiency: Improved queue visibility and potential utilisation of vacant appointment slots.
	•	Resource Management: Identification of peak-hour congestion and department bottlenecks.
	•	Management Decision-Making: KPI-driven operational monitoring.
	•	Service Communication: Consistent, AI-assisted delay announcements.
	•	Quality Improvement: Patient feedback and waiting-time analysis.
Illustrative Management Recommendations
Based on the prototype's simulated operational scenario:
	1.	Evaluate morning walk-in congestion and consider appropriate appointment-buffer allocation.
	2.	Explore dedicated express registration during peak periods.
	3.	Review department-specific waiting-time patterns.
	4.	Investigate scheduled appointment no-shows and vacant-slot utilisation.
	5.	Monitor patient satisfaction alongside waiting-time performance.
These are recommendations for management evaluation, not validated real-world outcomes.

⚙️ Getting Started
Option 1 — Run Locally
Step 1: Clone the repository.
git clone https://github.com/reetverma0401/Smart-OPD-AI.git
Step 2: Open the project folder.
cd Smart-OPD-AI
Step 3: Open the HTML application.
Double-click ai_studio_code.html or open it using your preferred modern web browser.
Step 4: Explore the four modules.
	•	Patient Assistant
	•	Receptionist Dashboard
	•	Hospital Admin
	•	Knowledge Base & Acceptance Tests
No separate backend installation is required for the built-in offline simulator.
Option 2 — Enable Google Gemini
The application supports optional Google Gemini integration.
	1.	Visit Google AI Studio.
	2.	Generate an API key.
	3.	Open the application's AI Settings.
	4.	Configure the supported model and API key.
	5.	Save the settings and test the assistant.
🔐 Security warning: The current prototype accepts the API key in browser-side JavaScript. This is suitable only for controlled experimentation with a test key. Never expose production API keys in a public GitHub repository. Production deployment should use a secure server-side API proxy, authentication, access controls and appropriate rate limits.

🎮 Explore the Application
Try these interactions after opening the application:
Module	Suggested interaction
Patient Assistant	Ask for Pediatrics OPD timings
Token Lookup	Check Token T-104
Patient Feedback	Submit an anonymous rating
Receptionist Dashboard	Filter Cardiology patients
Queue Management	Review a detected no-show slot
Delay Communication	Draft a 30-minute delay notice
Admin Dashboard	Explore peak-hour congestion
AI Operational Analyst	Ask why morning waiting times are high
Acceptance Testing	Run TC-01 to TC-08
📁 Repository Structure
smartopd-ai-hospital-management/
│
├── ai_studio_code.html
│   └── Complete SmartOPD AI application
│
└── README.md
    └── Project documentation

🔮 Future Development Roadmap
SmartOPD AI is designed as a foundation for further exploration.
Development area	Proposed enhancement
Patient Experience	Multilingual patient chatbot
Appointment Management	Real appointment booking integration
Queue Management	Real-time queue synchronisation
Hospital Integration	HIS / EMR connectivity
Analytics	Advanced visual dashboards
Notifications	SMS and WhatsApp updates
AI Governance	Audit logs and response evaluation
Security	Backend authentication and secure API management
Accessibility	Improved multilingual and accessible interface
🎓 Academic & Learning Context
Programme: MBA Healthcare & Hospital Management
Institution: Chitkara Business School, Chitkara University
Project Domain: Healthcare Management | Artificial Intelligence | Hospital Operations
Key Learning Outcomes
Through this project, the following concepts are explored:
	•	Understanding AI applications in hospital operations.
	•	Designing patient-centric digital healthcare workflows.
	•	Applying automation to routine OPD processes.
	•	Understanding healthcare KPIs and operational analytics.
	•	Exploring synthetic data generation and data-driven decision-making.
	•	Applying Human-in-the-Loop principles.
	•	Understanding responsible AI boundaries in healthcare.
	•	Translating hospital management challenges into technology-enabled solutions.

🌍 The Bigger Vision
The future of hospital management is not simply about adopting more technology.
It is about using technology meaningfully to improve the way healthcare organisations operate and the way patients experience care.
SmartOPD AI represents an exploration of that vision:
Smarter queues. Better coordination. Informed decisions. A more patient-centric OPD.

👩‍💻 Project Author
[Ms. Reet]
MBA Healthcare & Hospital Management
Chitkara Business School | Chitkara University
Interested in Healthcare Operations, Hospital Administration, Digital Health, AI in Healthcare and Data-Driven Management.

<p align="center"> <strong>🏥 SmartOPD AI | Reimagining OPD Operations Through Intelligent Technology</strong> <br/> <em>Built to explore the intersection of Healthcare Management, AI and Operational Excellence.</em> </p>
<p align="center"> ⭐ If you find this project interesting, consider starring the repository! </p>
