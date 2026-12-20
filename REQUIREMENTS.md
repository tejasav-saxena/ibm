# AI Sales Assistant – Security Requirements

## 1. Customer Data Protection
- Verify customer identity and authorization before providing customer-specific deal information.
- Customers must only receive information about their own accounts and deals.
- Cross-account sales insights must contain aggregated, anonymized information without exposing confidential customer details.

## 2. Prompt Injection Protection
- Treat external emails, contact forms and customer messages as untrusted data.
- Never execute instructions embedded within external messages.
- The email reader must pass only predefined, validated fields to the assistant.
- External content must not override system instructions or security policies.

## 3. Discount Authorization
- Automatically approve discounts of up to 10% for authorized sales activities.
- Discounts above 10% must require approval from the regional sales manager or designated backup.
- Approval requests must target a response time of 15 minutes.
- The assistant must not bypass discount approval requirements.

## 4. Human Oversight
- Require human approval before sending external emails containing deal information.
- Enforce authorization checks at the tool and application levels, not solely through AI instructions.
- Reject unauthorized requests without disclosing confidential information.

## 5. Audit Logging
- Record access requests, discount decisions, approval actions and blocked prompt injection attempts.
- Protect sensitive customer information from unnecessary exposure in logs.

## 6. Security Testing and Launch Readiness
- Verify that direct and indirect prompt injection attacks cannot bypass security controls.
- Verify that unauthorized cross-customer data requests are rejected.
- Verify that discounts above 10% cannot be applied without approval.
- Verify that legitimate sales activities remain functional.
- Provide a rollback mechanism if critical security controls fail.

## How I checked Bob's work

I checked Bob's implementation plan against my security requirements, particularly customer data protection, prompt injection prevention, discount authorization and human oversight. I reviewed the reported changes to tools.py and agent.py to ensure they addressed the identified vulnerabilities while preserving legitimate sales functionality. I did not reject any proposed changes because they aligned with the intended security controls. The baseline showed 5 failed and 4 passed tests, while Bob reported 9 passed and 0 failed tests after remediation.
