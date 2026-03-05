# Current State — Customer Onboarding Process

## Overview
This document describes the existing end-to-end workflow for onboarding a retail customer into the bank's core systems across digital and branch channels. It highlights key actors, manual steps, and inefficiencies observed.

## Actors
- Customer
- Front-line / Relationship Officer
- Operations team (Onboarding)
- Compliance team (KYC/AML)
- Core Banking System
- Third-party vendors (document verification, credit bureau) — limited or ad-hoc use

## Step-by-step Process
1. Customer starts application via digital channel or at branch. Basic personal data is captured.
2. Front-line staff (branch) or the digital form requires attachments: identity documents, proof of address, and supporting documents. Documents are typically uploaded or scanned.
3. Operations team receives a notification and manually reviews application for completeness.
4. Operations manually validate identity documents against a visual checklist; any unclear documents are flagged and application is sent back to customer for re-submission.
5. Operations perform manual KYC checks — looking up customer data in internal systems and ad-hoc checks with external bureaus or watchlists. Some checks are done by compliance officers.
6. Compliance team manually reviews flagged or higher-risk applications and requests additional documentation or remediation steps.
7. Once approved by compliance, operations manually create the customer record and account in the core banking system. This often involves manual data re-entry or copy/paste between systems because of limited integration.
8. Account is activated and customer is notified. If any core system validation fails, operations must reconcile records manually.

## Manual Steps and Inefficiencies
- Duplicate data entry: Customer data collected in the front-end is retyped into the core banking system by operations.
- Document handling: Manual review of images and scanned copies leads to high processing time and human error.
- KYC screening: Manual or semi-automated checks increase review times and inconsistent decisions.
- Handoffs and email/queue-based work allocation: Lack of streamlined task management leads to delays and lost context.
- No single source of truth: Multiple systems hold fragments of customer data, causing reconciliation work.
- Poor customer communication: Manual follow-ups or templated emails increase abandonment rates.
- Compliance bottlenecks: High volume of manual reviews for medium-risk profiles leads to queue backlogs.

## Impact
- Long lead times to account activation (days to weeks).
- Increased operational cost due to repetitive manual work.
- Higher application abandonment and lower conversion rate.
- Elevated compliance and audit risk due to inconsistent processes and weak trailability.

## Opportunities for Improvement
- Introduce digital identity verification and automated KYC screening to reduce manual reviews.
- Integrate front-end data capture with core banking to eliminate duplicate entry.
- Implement workflow orchestration and task routing for operations and compliance reviews.
- Improve customer communication with status tracking and clear next steps.


(End of current state summary)
