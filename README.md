# Phishing Email Investigation & Account Compromise

![Project](https://img.shields.io/badge/Project-SOC_Investigation-blue)
![Environment](https://img.shields.io/badge/Environment-Simulation-orange)
![Focus](https://img.shields.io/badge/Focus-Phishing_Analysis-purple)
![Severity](https://img.shields.io/badge/Severity-High-red)
![Framework](https://img.shields.io/badge/Framework-MITRE_ATT%26CK-red)
![Platform](https://img.shields.io/badge/Platform-Microsoft_365-blue)

## Executive Summary

This project documents a simulated Security Operations Center (SOC) investigation of a credential-phishing campaign impersonating Microsoft 365.

The investigation began with a user-reported phishing email and expanded into email header analysis, suspicious URL analysis, campaign scoping, authentication event correlation, MFA abuse analysis, and post-compromise mailbox investigation.

The simulated investigation identified one compromised Microsoft 365 account involving credential theft, MFA fatigue, unauthorized mailbox access, external email forwarding, and information exposure.

| Investigation Metric | Result |
|---|---|
| Phishing Email Recipients | 12 |
| User-Reported Phishing Emails | 1 |
| Recipients Who Clicked the URL | 2 |
| Phishing Click Rate | 16.7% |
| Recipients Who Submitted Credentials | 1 |
| Denied MFA Requests | 2 |
| Approved MFA Requests | 1 |
| Compromised Accounts Identified | 1 |
| Account Compromise Rate | 8.3% |
| MFA Approval to Successful Authentication | 9 seconds |
| Unauthorized Session Duration | Approximately 16 minutes |
| Emails Opened | 7 |
| Customer Invoice PDFs Downloaded | 1 |
| Emails Forwarded Externally | 2 |
| Final Incident Severity | High |
| Response Status | Simulated containment; follow-up recommended |

**Outcome:** Identified a simulated credential-phishing campaign resulting in cloud account compromise and information exposure. Documented investigation findings, containment procedures, remediation recommendations, and detection opportunities.

**Core Competencies:** Phishing Analysis · Email Security · Authentication Analysis · Incident Response · Microsoft 365 Security · MITRE ATT&CK

[View Incident Report](report/phishing-email-incident-report.pdf) | [Investigation Notes](analysis/investigation-notes.md) | [Phishing Email Evidence](evidence/phishing-email.md)

---

## Training Disclaimer

This project documents a simulated SOC investigation using synthetic email evidence and scenario-defined security events.

No production systems, real customer data, or live accounts were compromised. No live containment actions were performed.

The project demonstrates investigation methodology, analytical reasoning, incident documentation, and response planning.

Suspicious indicators are included for educational purposes and should not be visited or contacted.

---

## Investigation Objectives

- Analyze a reported phishing email for suspicious indicators.
- Interpret SPF, DKIM, and DMARC authentication results.
- Identify lookalike domains and social engineering techniques.
- Analyze suspicious URL components.
- Determine the scope of the phishing campaign.
- Identify recipients who interacted with the phishing URL.
- Investigate credential submission and subsequent authentication activity.
- Recognize MFA fatigue and authentication abuse.
- Assess Microsoft 365 account compromise.
- Investigate unauthorized mailbox activity and information exposure.
- Map attacker behavior to MITRE ATT&CK.
- Document containment, remediation, and detection recommendations.

---

## Investigation Workflow

```mermaid
flowchart TD
    A[User-Reported Phishing Email] --> B[Email and Header Analysis]
    B --> C[URL and Indicator Analysis]
    C --> D[Campaign Scoping]
    D --> E[Recipient Interaction Analysis]
    E --> F[Credential Compromise Assessment]
    F --> G[MFA and Authentication Analysis]
    G --> H[Microsoft 365 Account Compromise]
    H --> I[Mailbox Investigation]
    I --> J[Information Exposure Assessment]
    J --> K[Simulated Containment and Remediation]
    K --> L[Incident Reporting and Follow-Up]
```

---

## Phishing Email Analysis

The reported email impersonated Microsoft Security and warned recipients that their Microsoft 365 passwords would expire.

The message threatened suspension of email and Microsoft Teams access unless recipients verified their credentials within 30 minutes.

| Indicator | Finding |
|---|---|
| Brand Impersonated | Microsoft 365 |
| Sender Domain | `micros0ft-support[.]com` |
| Sender Technique | Lookalike domain / typosquatting |
| Social Engineering | Urgency, fear, and credential solicitation |
| SPF | Fail |
| DKIM | None |
| DMARC | Fail |
| Suspicious URL | `hxxps://microsoft-accountverify[.]example/login` |
| Classification | Credential Phishing |

Failed email authentication was evaluated alongside other suspicious indicators rather than treated as conclusive evidence by itself.

The phishing destination represents a fraudulent credential-harvesting page within the synthetic scenario.

No live URL visitation, domain-age verification, DNS resolution, or external reputation lookup was performed.

Detailed analysis is available in the [Phishing Email Evidence](evidence/phishing-email.md).

---

## Campaign Scope

| Campaign Activity | Count | Percentage of Recipients |
|---|---:|---:|
| Email Recipients | 12 | 100% |
| Phishing Reports | 1 | 8.3% |
| URL Clicks (Unique Recipients) | 2 | 16.7% |
| Credential Submissions | 1 | 8.3% |
| Compromised Accounts | 1 | 8.3% |

Of the two recipients who clicked the phishing URL, one submitted credentials.

The employee who reported the phishing email did not click the link.

The second employee who clicked the URL had no detected credential submission within the available scenario information. Additional account review was recommended.

---

## Incident Timeline

**Incident Date:** September 29, 2026

| Time | Event |
|---|---|
| 09:12:04 | Reported phishing email timestamp |
| 09:18 | Phishing email reported |
| Time not specified | Two recipients clicked the phishing URL |
| Time not specified | One recipient submitted credentials |
| 09:58:41 | First MFA request denied |
| 09:59:13 | Second MFA request denied |
| 10:02:52 | Third MFA request approved |
| 10:03:01 | Successful unauthorized Microsoft 365 authentication |
| 10:07:16 | Unauthorized inbox forwarding rule created |
| Approximately 10:03–10:19 | Unauthorized mailbox activity |
| Approximately 10:19 | End of documented unauthorized session period |

The reported email header specifies a UTC-04:00 offset. Other scenario timestamps do not independently specify a time zone. The timeline assumes a consistent local time reference.

---

## Authentication and MFA Analysis

Following credential submission, the affected employee received multiple MFA authentication requests.

The employee denied the first two requests before approving a third.

Successful authentication from an unfamiliar source IP occurred nine seconds after the MFA approval.

| Authentication Metric | Duration |
|---|---|
| First MFA Denial to Second Denial | 32 seconds |
| First MFA Denial to MFA Approval | 4 minutes, 11 seconds |
| MFA Approval to Successful Authentication | 9 seconds |
| Successful Authentication to Forwarding Rule Creation | 4 minutes, 15 seconds |

The activity is consistent with MFA fatigue following credential theft.

The approved MFA request was not treated as proof that the subsequent authentication was legitimate.

The combination of credential submission, repeated MFA requests, unfamiliar source IP, successful authentication, and unauthorized mailbox activity supported the account-compromise assessment within the simulated scenario.

---

## Post-Compromise Investigation

The unauthorized Microsoft 365 session lasted approximately 16 minutes.

| Activity | Investigation Finding |
|---|---|
| Mailbox Access | Seven emails opened |
| Internal Communications | Unauthorized access identified |
| Customer Invoice | One PDF downloaded |
| Inbox Forwarding Rule | Unauthorized external forwarding rule created |
| External Email Forwarding | Two emails forwarded |
| Expense Application | Password-reset email accessed and link opened |
| Secondary Application Compromise | Not established |
| Additional Microsoft 365 Account Compromise | Not identified |

### Information Exposure Assessment

The simulated investigation documented unauthorized mailbox access, customer invoice collection, and external disclosure of two emails.

The customer invoice download establishes unauthorized collection within the scenario. Further transfer of the invoice through another mechanism was not established.

The opened password-reset link created a potential risk to an internal expense application. However, no successful unauthorized login to that application was identified.

Additional investigation was recommended to determine the sensitivity and downstream impact of the exposed information.

---

## Indicators of Compromise (IOCs)

| Indicator Type | Value (Defanged) |
|---|---|
| Sender Address | `security-alert@micros0ft-support[.]com` |
| Sender Domain | `micros0ft-support[.]com` |
| Sending Mail Server | `mail.micros0ft-support[.]com` |
| Synthetic Sending IP | `203[.]0[.]113[.]77` |
| Phishing Domain | `microsoft-accountverify[.]example` |
| Phishing URL | `hxxps://microsoft-accountverify[.]example/login` |
| Unauthorized Authentication IP | `198[.]51[.]100[.]24` |
| Message-ID | `847291@micros0ft-support[.]com` |

The IP addresses belong to reserved documentation ranges, and `.example` is reserved for documentation.

These indicators are provided for simulated investigation and correlation purposes. They are not independently verified live threat intelligence.

---

## MITRE ATT&CK Mapping

| Technique ID | Technique | Supporting Behavior |
|---|---|---|
| [T1566.002](https://attack.mitre.org/techniques/T1566/002/) | Spearphishing Link | Email containing a credential-phishing link |
| [T1621](https://attack.mitre.org/techniques/T1621/) | Multi-Factor Authentication Request Generation | Repeated MFA requests followed by approval |
| [T1078.004](https://attack.mitre.org/techniques/T1078/004/) | Valid Accounts: Cloud Accounts | Unauthorized access using a compromised Microsoft 365 account |
| [T1114](https://attack.mitre.org/techniques/T1114/) | Email Collection | Unauthorized access to mailbox contents |
| [T1114.003](https://attack.mitre.org/techniques/T1114/003/) | Email Forwarding Rule | Unauthorized external email forwarding |

The techniques were selected based on behaviors described in the synthetic scenario.

T1114.003 is a sub-technique of T1114. These mappings describe related behaviors rather than five independent attacks.

---

## Incident Severity Assessment

**Final Severity: High**

The severity classification was based on:

- Credential theft.
- Successful unauthorized cloud authentication.
- MFA abuse.
- Unauthorized mailbox access.
- Creation of an external forwarding rule.
- Access to internal communications.
- Customer invoice collection.
- External email disclosure.
- Potential secondary application risk.

Incident severity reflects the impact and risk associated with the incident.

Containment status describes the progress of response activities and does not eliminate the impact of activity that already occurred.

---

## Incident Response

### Simulated Containment

- Disable the compromised Microsoft 365 account.
- Initiate a password reset.
- Revoke active sessions and authentication tokens where supported.
- Preserve the unauthorized forwarding rule as evidence.
- Remove the unauthorized forwarding rule.

### Recommended Remediation

- Review registered MFA methods and account recovery settings.
- Investigate additional inbox rules and mailbox permissions.
- Quarantine or remove phishing messages from affected mailboxes.
- Block relevant malicious indicators where appropriate.
- Investigate the second recipient who clicked the phishing URL.
- Invalidate the expense-application password-reset link.
- Review secondary application authentication activity.
- Assess the sensitivity of exposed information.
- Escalate findings to appropriate organizational stakeholders.
- Verify remediation effectiveness before restoring account access.

---

## Detection and Prevention Recommendations

| Detection Opportunity | Recommended Monitoring |
|---|---|
| Credential Phishing | Lookalike domains, suspicious URLs, and email authentication failures |
| Campaign Scoping | Matching sender, subject, URL, and recipient activity |
| MFA Fatigue | Repeated denied MFA requests followed by approval |
| Suspicious Authentication | Unfamiliar IP addresses, devices, and locations |
| Cloud Account Compromise | Suspicious authentication followed by unusual mailbox activity |
| External Email Forwarding | Creation or modification of external forwarding rules |
| Secondary Account Risk | Password-reset activity following suspected compromise |

### Recommended Security Controls

- Phishing-resistant MFA.
- MFA number matching where applicable.
- Conditional Access policies.
- Risk-based authentication controls.
- Restrictions on unauthorized external forwarding.
- Email authentication and anti-phishing protections.
- User-reported phishing workflows.
- Targeted security awareness training.

These recommendations represent proposed improvements. No production detection rules or security controls were deployed or tested.

---

## Skills Demonstrated

- Security Operations Center investigation methodology
- Phishing email analysis
- Email header analysis
- SPF, DKIM, and DMARC interpretation
- Suspicious URL analysis
- Social engineering identification
- Indicator documentation and defanging
- Campaign scoping
- Authentication event correlation
- MFA fatigue recognition
- Microsoft 365 account-compromise analysis
- Post-compromise mailbox investigation
- Incident timeline reconstruction
- Information exposure assessment
- MITRE ATT&CK mapping
- Incident severity assessment
- Containment and remediation planning
- Detection and prevention recommendations
- Technical and executive communication
- Evidence-based incident documentation

---

## Evidence Limitations

This project uses synthetic email evidence and scenario-defined security events.

- Email headers are simplified synthetic records.
- Authentication results were supplied by the scenario.
- No live threat-intelligence or domain reputation lookup was performed.
- Raw campaign-delivery, URL-click, authentication, and mailbox audit logs were not supplied for independent validation.
- Campaign metrics were calculated from the supplied scenario information.
- Exact credential-submission and containment timestamps were not supplied.
- Complete identity-session and token details were unavailable.
- The sensitivity of the customer invoice and forwarded messages was not independently verified.
- Additional organization-wide compromise cannot be ruled out using the limited scenario information.
- Containment actions represent a simulated response workflow.

These limitations define the scope of the investigation and distinguish documented scenario findings from independently verified production evidence.

---

## Repository Structure

```text
phishing-email-investigation/
├── README.md
├── analysis/
│   └── investigation-notes.md
├── evidence/
│   └── phishing-email.md
└── report/
    └── phishing-email-incident-report.pdf
```

## Project Documentation

| Document | Description |
|---|---|
| [Phishing Email Evidence](evidence/phishing-email.md) | Synthetic email, headers, authentication analysis, URL analysis, social engineering techniques, and indicators |
| [Investigation Notes](analysis/investigation-notes.md) | Detailed campaign investigation, timeline correlation, account compromise, mailbox analysis, and response recommendations |
| [Formal Incident Report](report/phishing-email-incident-report.pdf) | Executive and technical incident findings, impact assessment, MITRE ATT&CK mapping, and response procedures |

---

## Key Lessons

This investigation reinforced that phishing investigations should extend beyond the initial email.

A successful credential-phishing attack may lead to authentication abuse, unauthorized cloud access, mailbox collection, external forwarding, and additional account exposure.

The project also demonstrated the importance of:

- Correlating multiple security indicators.
- Investigating suspicious authentication activity.
- Recognizing MFA fatigue.
- Separating documented findings from assumptions.
- Distinguishing unauthorized access from external disclosure.
- Separating incident severity from containment status.
- Documenting evidence limitations.
- Recommending additional investigation when incident scope remains uncertain.

---

## Final Assessment

This simulated investigation demonstrates a structured SOC workflow from initial phishing detection through account-compromise assessment, post-compromise investigation, information exposure analysis, and incident response planning.

The project emphasizes analytical reasoning, accurate technical documentation, and evidence-based conclusions while acknowledging the limitations of a synthetic training environment.
