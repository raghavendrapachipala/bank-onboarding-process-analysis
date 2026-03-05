# Future State — Customer Onboarding Process

## Vision
Design a streamlined, largely automated onboarding workflow that reduces manual effort, accelerates account activation, and ensures auditable compliance while delivering a frictionless customer experience.

## Key Automation Components
- Digital ID verification (photo ID + liveness) integrated with the application flow.
- Automated KYC screening against sanctions, PEP, and adverse media via a KYC screening provider.
- Data orchestration layer to map and transmit customer data to the core banking system via APIs.
- Automated document intake with OCR and validation to extract key fields and verify authenticity.
- Workflow engine for task routing, exception handling, and SLA-driven escalations.

## Future-state Step-by-step Process
1. Customer begins application in the digital channel or at branch. Data captured via form fields and optionally pre-filled using existing customer identifiers.
2. Customer performs digital ID verification: uploads ID and completes a selfie/liveness check. The third-party vendor returns an identity verification confidence score.
3. The system automatically extracts document data via OCR and validates document authenticity checks.
4. Real-time automated KYC screening runs against sanctions/PEP/adverse media lists and credit bureau (if required). Any high-risk flags generate an exception workflow.
5. Low-risk applications proceed automatically. The orchestration layer maps captured data and calls the core banking API to create a customer record and account.
6. For exceptions (insufficient verification score or KYC hits), workflow routes the case to operations with contextual data, suggested remediation steps, and required documents.
7. Compliance reviews flagged cases via a dedicated UI, records decisions, and attaches remediation notes. Approvals are automatically logged in the audit trail.
8. Once the account is created and validated in the core banking system, notifications are sent to the customer and account credentials are provisioned.

## Benefits of Future State
- Significantly reduced end-to-end onboarding time (minutes to hours for low-risk customers).
- Lower manual effort and operational cost.
- Improved detection of high-risk customers with consistent KYC screening and an auditable trail.
- Better customer experience with faster activation, status updates, and fewer manual follow-ups.

## Implementation Considerations
- Select and validate third-party ID/KYC providers for accuracy and regulatory acceptance.
- Build robust error handling and human-in-the-loop workflows for exceptions.
- Ensure secure API integration and data protection in transit and at rest.
- Plan phased rollout (digital channel first, followed by branch-assisted onboarding).

(End of future state summary)
