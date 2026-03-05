# User Stories — Bank Customer Onboarding

Below are 10 Agile user stories for the customer onboarding system. Each story includes acceptance criteria.

1) As a prospective customer, I want to complete an online application so that I can open a bank account quickly.

Acceptance Criteria:
- The application captures required personal fields (name, DOB, address, contact).
- Customer can upload ID and proof-of-address documents.
- Application progress is saved and resumable.

2) As a system, I want to perform digital ID verification (document + liveness) so that the customer's identity can be validated automatically.

Acceptance Criteria:
- Third-party ID verification is invoked upon document upload.
- Verification response (pass/fail/score) is recorded in the case.
- Failed verification triggers an exception workflow.

3) As a system, I want to run automated KYC screening (sanctions/PEP/watchlists) so that compliance risk is assessed early.

Acceptance Criteria:
- KYC screening runs automatically after identity verification.
- Screening results are logged with risk score and details.
- Matches generate a flagged case for compliance review.

4) As an operations user, I want a consolidated case management UI so that I can efficiently review and resolve exceptions.

Acceptance Criteria:
- Cases show applicant data, verification results, and recommended actions.
- Operations can request additional documents or escalate to compliance.
- All actions are logged with timestamps and user IDs.

5) As a system, I want to map and send verified customer data to the core banking API so that account creation is automated.

Acceptance Criteria:
- Data mapping configuration supports required core banking fields.
- Successful API calls result in a created account record and capture of account ID.
- API failures are logged and retried; persistent failures create manual work items.

6) As a compliance user, I want to review flagged KYC cases with supporting evidence so that I can make approval decisions.

Acceptance Criteria:
- Compliance can see all screening hits, supporting documents, and vendor reports.
- Compliance can approve, reject, or request remediation with rationale.
- Decisions are auditable and immutable once recorded.

7) As a customer, I want real-time status updates so that I know the progress of my application.

Acceptance Criteria:
- Customers receive email/SMS/in-app notifications for major status changes.
- A status page shows current state and next steps.

8) As an admin, I want role-based access control so that only authorized users can perform sensitive actions.

Acceptance Criteria:
- System enforces RBAC for operations, compliance, and admin roles.
- Unauthorized actions are blocked and logged.

9) As a product owner, I want configurable risk rules so that business can adjust routing thresholds without code changes.

Acceptance Criteria:
- Risk thresholds and routing rules are editable via an admin UI.
- Rule changes are versioned and auditable.

10) As an auditor, I want a complete audit trail of onboarding actions to satisfy regulatory reviews.

Acceptance Criteria:
- All verification, screening, user decisions, and data transmissions are timestamped and stored.
- Audit logs are exportable for defined retention windows.

(End of user stories)
