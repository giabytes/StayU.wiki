# Description
Dropout rates are one of the biggest problems facing universities. Although the causes are diverse, it is possible to use techniques that allow early identification of students at risk of dropping out. **StayU** is a web application designed to help college students prevent dropping out. **StayU** uses an early warning system powered by a powerful algorithm that analyzes data from multiple sources — such as attendance, academic performance, and payment history. Based on a calculated risk score, the platform activates personalized support and contact pathways to help prevent student dropout.

# Problem
Dropout is one of the major problems facing universities and technological institutes. Dropout rates during the first year can reach up to 32%. Multiple causes such as financial difficulties, lack of motivation, and work overload can put a student at risk of dropping out, and many universities lack mechanisms to identify potential dropouts at an early stage.

# Founders and Roles
| Member | Role | Email |
|---|---|---|
| Gia Mariana Calle | Scrum Master/ Tester | gmcalleh@eafit.edu.co |
| John Esteban Duarte | Architect / Programmer | jeusugad@eafit.edu.co |
| Nathaly Ramirez Henao | UX Designer / Programmer | nramirezh@eafit.edu.co |

# Innovation and Differentiation of the Product/Service
Our solution is aligned with the needs of the target market. Current university systems in Colombia and Latin America often focus only on academic tracking or administrative processes, without integrating a holistic perspective of student well-being. StayU differentiates itself by combining academic data, attendance, financial information, and early alerts from professors to provide a comprehensive risk analysis model.

Unlike other platforms, which either rely solely on student engagement (gamification) or provide only attendance-based alerts, StayU is designed for university staff—wellbeing professionals, academic coordinators, and professors—enabling them to take timely and personalized actions. This makes the solution not only innovative, but also more effective in addressing the complex reasons behind student dropout.

# Target Market
Our target market is universities and higher education institutions in Colombia that are facing increasing challenges with student retention. The primary users of the system are wellbeing staff, academic coordinators, and professors, who require reliable tools to identify students at risk of dropping out and to intervene proactively.

# Strengths and Weaknesses Analysis

## Strengths:

* Comprehensive risk analysis model that integrates academic, financial, attendance, and behavioral data.

* Early intervention mechanisms through direct communication and personalized support routes.

* Designed specifically for the university context in Colombia, where existing international solutions are often costly and less adaptable.

* Microservices architecture ensures scalability, flexibility, and integration with existing university systems.

## Weaknesses:

* The system depends on the quality and completeness of data from university sources (academic, financial, and attendance systems).

* Requires initial training and adoption effort from university staff to integrate into their workflows.

* As a new solution, it still needs validation with real-world institutional pilots to prove long-term impact.

# Established Objectives
Our success criteria are defined by the company as follows:

| Metric                          | Description                                                                 | Timeframe     |
|---------------------------------|-----------------------------------------------------------------------------|---------------|
| Dropout Reduction               | Reduce first-year dropout from ~32% to 20%.                                 | Long-term     |
| High-Risk Intervention Rate     | Intervene in at least 70% of students identified as high-risk.              | Short-term    |

These objectives are both clear and measurable, and they are realistic considering the available institutional data, staff involvement, and intervention strategies. While reducing dropout significantly is ambitious, it is achievable if the system is implemented gradually and supported by staff training.

Additionally, we also recommend measuring other success criteria, in line with the process, such as:
| Metric                          | Description                                                                 | Timeframe     |
|---------------------------------|-----------------------------------------------------------------------------|---------------|
| Risk Model Accuracy             | Percentage of students correctly identified as at risk (e.g., AUC, precision, recall). | Short-term    |
| Response Time                   | Average time taken by Wellbeing Staff to contact a student after receiving an alert. | Short-term    |
| Staff Engagement                | Percentage of alerts that are addressed by Wellbeing Staff.                 | Short-term    |
| User Satisfaction               | Satisfaction levels of Wellbeing Staff and Coordinators, measured through surveys. | Short-term    |
| Institutional Adoption          | Number of universities and academic programs actively implementing StayU.   | Long-term     |



# Users
## Wellbeing Staff
The wellbeing staff are the primary users of the system. They can log into StayU to view students identified as at risk of dropping out and initiate direct support actions. When a student surpasses a predefined risk threshold, the system automatically sends an alert to the wellbeing team. From there, they can contact the student through a direct WhatsApp link and activate the appropriate support and prevention route, such as psychological counseling, academic tutoring, or financial aid. Additionally, they are responsible for registering the actions taken and tracking the student’s progress over time.

## Professors
Professors interact with the system by reporting early warning signs related to their students. While they do not upload grades or attendance directly to StayU, they are responsible for doing so in the external academic platform integrated with the system. Based on this data and other risk indicators, professors receive notifications when one of their students reaches a critical risk level, helping them stay informed and involved in the prevention process.

## Academic Coordinators
Academic coordinators have access to the system to view dropout statistics by academic program at any time. In addition, the system automatically sends them summary reports mid-semester and at the end of the semester to support decision-making and proactive interventions at the program level. Their role is focused on analyzing data to take broader academic actions aimed at reducing student dropout rates.

# Related Systems
## Educational Platform
StayU integrates with the university’s educational platform to access key data such as student grades and attendance records. This academic information serves as a critical input for the system’s risk analysis, helping detect potential dropout due to academic struggles or underlying psychological factors.

## Payment Platform
StayU connects to the university’s payment system to retrieve information about each student’s payment status, due dates, and potential delays. These financial indicators are incorporated into the risk scoring algorithm to identify students who may be at risk of dropping out due to economic difficulties.

## University User Database
StayU integrates with the university’s existing user database to retrieve user roles and credentials. This allows the system to authenticate users such as professors, wellbeing staff, and academic coordinators directly through their institutional accounts, without the need to create new user profiles within StayU. Access permissions are assigned based on the roles already defined in the university’s system.

# Context Diagram
<img width="900" height="550" alt="Diagrama de contexto - StayU" src="https://github.com/user-attachments/assets/8e2a960a-4920-4455-86c2-0e6ff7734a3a" />

# Interaction Process
<img width="900" height="400" alt="Diagrama de flujo - StayU" src="https://github.com/user-attachments/assets/b4d7b137-1249-4239-89aa-8f5b505503da" />

# Project Glossary

| Term | Definition |
| -- | -- |
| Wellbeing Staff | University personnel responsible for monitoring and supporting students' mental health and overall wellbeing |
| At Risk Student | A student identified by the system or staff as having indicators of distress or vulnerability |
| Risk Alert | A notification triggered when a student's risk level increases based on predefined thresholds |
| Alert Threshold | A configurable limit that determines when a risk alert should be triggered |
| Contact Student | A manual action by Wellbeing Staff to reach out to a student, typically via WhatsApp or email |
| Notification Template | A pre-designed message format used to contact students, often with placeholders for personalization |
| Backend Service | The server-side logic that processes data, triggers alerts, and sends notifications |
| Trigger | An event or condition that activates an automated process, such as sending a risk alert |
| Risk Score / Risk Level | A calculated value that represents a student’s current risk status, based on data inputs |
| Manual Intervention | Direct action taken by Wellbeing Staff when automated alerts require human follow-up |
| Student Profile | A UI view showing the student's risk status, contact history, and personal details |
| Dashboard | An interface that provides an overview of student statuses, alerts, and actions |
