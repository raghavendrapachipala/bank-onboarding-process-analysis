# UAT Test Cases — Customer Onboarding

Below are 10 UAT test cases for validating the onboarding solution.

TC-001: Successful digital onboarding (low risk)
- Description: End-to-end digital application with valid ID and successful KYC screening.
- Expected Result: Account created in core banking system; customer receives confirmation; no human intervention required.

TC-002: ID verification failure
- Description: Applicant uploads a manipulated or unreadable ID causing vendor verification to fail.
- Expected Result: Application is flagged; customer receives instruction to resubmit documents; case is routed to operations.

TC-003: KYC watchlist match
- Description: Automated KYC screening returns a match on sanctions/PEP list.
- Expected Result: Application is placed in compliance review; compliance can approve or reject with notes; audit log recorded.

TC-004: OCR extraction mismatch
- Description: OCR extracts incorrect DOB leading to data inconsistency.
- Expected Result: System highlights extraction confidence below threshold; operations can correct extracted fields and reprocess.

TC-005: Core banking API failure
- Description: API call to create account returns an error or times out.
- Expected Result: System retries per policy; after retries fail, a manual work item is created for operations with error details.

TC-006: Resumable application
- Description: Customer starts application, leaves and returns later to complete it.
- Expected Result: Previously entered data is persisted; customer resumes from last saved step.

TC-007: Role-based access enforcement
- Description: A user with operations role attempts to perform compliance-only action.
- Expected Result: Action is blocked; attempt logged; user receives an authorization error message.

TC-008: Notification delivery
- Description: Customer receives status change notifications via email/SMS.
- Expected Result: Notifications sent and delivery status recorded; customer sees updated status in UI.

TC-009: Audit log completeness
- Description: Verify audit trail contains entries for verification, decisions, and account creation.
- Expected Result: Audit log contains timestamped entries for all critical events and is exportable.

TC-010: High-volume onboarding load
- Description: System handles a simulated surge (10x normal onboarding volume) for short period.
- Expected Result: System processes low-risk flows within SLA; high-risk cases are queued for human review; performance metrics collected.

(End of UAT test cases)
