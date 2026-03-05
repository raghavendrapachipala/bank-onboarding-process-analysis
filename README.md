# Bank Customer Onboarding Process Improvement

## Project Overview
This Business Analyst portfolio project documents an initiative to modernize and automate the bank's customer onboarding process. The artifacts in this repository capture the current-state analysis, future-state design, business requirements, user stories, UAT test cases, and supporting diagrams.

## Business Problem
The bank's existing onboarding process is manual, slow, and error-prone, leading to poor customer conversion, high operational cost, and compliance risk. The project aims to reduce onboarding time, automate identity verification and KYC, and improve data accuracy and auditability.

Example 1: Analyzed the bank customer onboarding process to identify inefficiencies in manual KYC verification.

Example 2: Designed a future-state workflow introducing automated identity verification and compliance screening.

## Current State Analysis
The current onboarding flow contains multiple manual handoffs between front-line staff, operations, and compliance. Key inefficiencies include duplicate data entry, manual document verification, and long processing times.

## Future State Solution
The proposed future state introduces:
- Digital ID verification (liveness and OCR)
- Automated KYC screening (sanctions/PEP/watchlists)
- API-driven integration with the core banking system
- Workflow orchestration with human-in-the-loop for exceptions

## Artifacts Created

• Business Requirements Document (BRD) — `04_requirements/BRD.md`
• Current and Future State Process Flows — `02_current_state/current_state_process.md`, `03_future_state/future_state_process.md`
• Agile User Stories — `05_user_stories/user_stories.md`
• UAT Test Cases — `06_testing/uat_test_cases.md`
• Problem Statement — `01_problem_statement/problem_statement.md`
• Diagrams — `07_diagrams/` (process & snapshot images)

## Tools Used
- Business analysis and documentation: Markdown
- Diagram tools: draw.io / Lucidchart / Visio (original designs)
- Implementation: Third-party ID/KYC vendors, Core banking APIs
- Dev tools: Git, VS Code

## Process Flow Diagrams
Recruiters and stakeholders prefer visuals — below are the included process diagram images.

### Current State
![Current State](07_diagrams/current_state_process.png)

### Future State
![Future State](07_diagrams/future_state_process.png)

### Additional Snapshots
BRD excerpt: ![BRD Snapshot](07_diagrams/brd_snapshot.png)

User stories excerpt: ![User Stories Snapshot](07_diagrams/user_stories_snapshot.png)

## How to use this repo
- Review `01_problem_statement/problem_statement.md` and `04_requirements/BRD.md` for business rationale and requirements.
- Use `05_user_stories/user_stories.md` as the basis for sprint planning and backlog creation.
- Use `06_testing/uat_test_cases.md` to validate acceptance during UAT.
- Add additional diagrams into `07_diagrams` to illustrate workflows and integration architecture.

## Next steps
- Add vendor evaluation results and selected vendor contracts.
- Populate `07_diagrams` with sequence and architecture diagrams.
- Create a project roadmap and sprint plan tied to the BRD.

(End of README)
