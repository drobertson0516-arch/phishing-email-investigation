# Phishing Investigation & Account Compromise — Analyst Notes

## Incident Overview

| Field | Details |
|---|---|
| Organization | Northstar Financial Services (fictional) |
| Incident Date | September 29, 2026 |
| Incident Type | Credential Phishing / Cloud Account Compromise |
| Initial Detection | User-reported phishing email |
| Initial Reporter | Rachel Kim |
| Affected Platform | Microsoft 365 |
| Final Severity | High |
| Response Status | Simulated containment; further impact assessment recommended |

A phishing campaign impersonating Microsoft 365 targeted 12 employees at Northstar Financial Services. The message warned recipients that their Microsoft 365 passwords would expire and pressured them to verify their credentials within 30 minutes.

One employee reported the email as phishing. The simulated investigation identified two employees who clicked the embedded link and one employee who submitted credentials.

The investigation expanded from email analysis into campaign scoping, authentication analysis, MFA abuse, unauthorized account access, mailbox investigation, and incident response.

> **Training Disclaimer:** This investigation uses synthetic email evidence and scenario-defined security events for cybersecurity training and portfolio purposes. No production systems, real customer data, or live accounts were compromised. No live containment actions were performed.

---

## 1. Initial Email Analysis

The reported email was reviewed to identify suspicious sender characteristics, authentication results, embedded links, and social engineering techniques.

| Indicator | Observation | Assessment |
|---|---|---|
| Display Name | Microsoft Security | Brand impersonation |
| Sender Domain | `micros0ft-support[.]com` | Lookalike domain |
| Subject | URGENT: Your Microsoft 365 Password Expires Today | Artificial urgency |
| SPF | Fail | Sender authorization failure |
| DKIM | None | No signature available for validation |
| DMARC | Fail | Domain authentication failure |
| Embedded URL | External account-verification domain | Suspicious destination |
| Requested Action | Verify account credentials | Credential solicitation |
| Deadline | 30 minutes | Social engineering pressure |

The sender domain substituted the number zero for the letter O in Microsoft, consistent with a typosquatting technique.

The message also threatened immediate suspension of email and Microsoft Teams access, creating pressure for recipients to act without independently verifying the request.

Failed email authentication was not treated as conclusive evidence of malicious intent by itself. The combined indicators supported classification of the message as credential phishing within the synthetic scenario.

### Initial Analyst Decision

Escalate the reported message for campaign scoping, recipient-interaction analysis, and investigation of potential credential compromise.

Detailed email headers, authentication explanations, and indicators are documented in the [Phishing Email Evidence](../evidence/phishing-email.md).

---

## 2. URL Analysis

### Suspicious Destination

`hxxps://microsoft-accountverify[.]example/login`

| Component | Observation |
|---|---|
| Scheme | HTTPS |
| Hostname | `microsoft-accountverify[.]example` |
| Path | `/login` |
| Visible Link Text | Verify Microsoft 365 Account |
| Suspected Purpose | Credential Harvesting |

The destination combines Microsoft branding with account-verification terminology to create an appearance of legitimacy.

The use of HTTPS does not establish that a website is trustworthy.

### Scenario-Defined Credential Harvesting Behavior

Within the simulated investigation:

- The destination represents a fraudulent Microsoft 365 sign-in page.
- The page imitates a legitimate authentication interface.
- The page requests an email address and password.
- Submitted credentials are collected by the simulated attacker.

### URL Analysis Limitations

The `.example` top-level domain is reserved for documentation.

No live URL visitation, DNS resolution, WHOIS lookup, domain-age verification, sandbox execution, or external threat-intelligence reputation lookup was performed.

The absence of verified reputation information should be treated as unknown rather than evidence that a destination is safe.

### Classification

**Malicious — Credential Phishing (Synthetic Scenario)**

The combination of brand impersonation, suspicious destination, credential solicitation, and scenario-defined credential-harvesting behavior supports this classification.

---

## 3. Campaign Scope

The simulated campaign investigation identified the following results:

| Campaign Metric | Count | Percentage of Recipients |
|---|---|---|
| Phishing Email Recipients | 12 | 100% |
| User Reports | 1 | 8.3% |
| Recipients Who Clicked | 2 | 16.7% |
| Recipients Who Submitted Credentials | 1 | 8.3% |
| Compromised Microsoft 365 Accounts | 1 | 8.3% |

Of the two recipients who clicked the phishing URL, one submitted credentials, representing 50% of the users who clicked.

### Recipient Interaction Assessment

The employee who reported the phishing email did not click the embedded link.

One employee clicked the phishing URL and submitted credentials.

A second employee clicked the phishing URL but had no detected credential submission within the available scenario information.

The second employee's account should still be reviewed for suspicious authentication, unexpected MFA activity, and other signs of compromise.

### Recommended Campaign Scoping Pivots

- Sender email address and domain.
- Email subject.
- Message-ID.
- Embedded URL and destination hostname.
- Email delivery and recipient records.
- URL-click telemetry.
- User-reported interactions.
- Authentication activity following email interaction.

No additional compromised Microsoft 365 accounts were identified within the available scenario information. This does not establish that additional compromise was impossible.

---

## 4. Account Compromise Analysis

The employee who submitted credentials subsequently received multiple MFA authentication requests.

### Authentication Sequence

| Time | Event |
|---|---|
| 09:58:41 | MFA challenge denied |
| 09:59:13 | MFA challenge denied |
| 10:02:52 | MFA challenge approved |
| 10:03:01 | Successful authentication from unfamiliar source IP |
| 10:07:16 | Unauthorized inbox forwarding rule created |

**Suspicious Authentication IP:** `198[.]51[.]100[.]24`

The source IP belongs to the TEST-NET-2 documentation range, `198.51.100.0/24`, and represents synthetic authentication infrastructure.

### Authentication Timing Analysis

| Metric | Duration |
|---|---|
| First MFA denial to second denial | 32 seconds |
| First MFA denial to MFA approval | 4 minutes, 11 seconds |
| MFA approval to successful authentication | 9 seconds |
| Successful authentication to forwarding rule creation | 4 minutes, 15 seconds |

The employee reported rejecting the first two MFA requests but approving the third because they believed Microsoft required confirmation.

The repeated authentication prompts followed by an approved request are consistent with MFA fatigue, also known as MFA bombing or MFA push spam.

The successful authentication occurred nine seconds after the MFA approval, supporting correlation between the authentication request and subsequent account access.

### Distinguishing MFA Fatigue from Password Spraying

Password spraying involves attempting one or a small number of passwords against multiple accounts.

MFA fatigue involves repeated authentication prompts intended to influence a user into approving an authentication request.

Within this scenario, credentials had already been obtained through phishing before the repeated MFA requests occurred.

The observed activity is therefore consistent with credential phishing followed by MFA request generation rather than password spraying.

### Analyst Assessment

The combination of scenario-defined credential submission, repeated MFA requests, user-reported approval, unfamiliar source IP, successful authentication, and subsequent unauthorized mailbox activity supports the account-compromise assessment.

The available information does not establish the precise authentication mechanism, token characteristics, or complete identity-session details.

---

## 5. Consolidated Incident Timeline

All events occurred on September 29, 2026.

| Time | Event |
|---|---|
| 09:12:04 | Reported phishing email timestamp |
| 09:18 | Phishing email reported by Rachel Kim |
| Time not specified | Two recipients clicked the phishing URL |
| Time not specified | One recipient submitted credentials |
| 09:58:41 | First MFA request denied |
| 09:59:13 | Second MFA request denied |
| 10:02:52 | Third MFA request approved |
| 10:03:01 | Successful unauthorized authentication |
| 10:07:16 | Unauthorized external forwarding rule created |
| Approximately 10:03–10:19 | Unauthorized mailbox activity |
| Approximately 10:19 | End of documented unauthorized session period |

### Timeline Limitations

The reported email header specifies a UTC-04:00 offset. The remaining scenario timestamps do not independently specify a time zone.

The timeline assumes a consistent local time reference for the synthetic investigation.

Exact URL-click, credential-submission, individual mailbox-access, email-forwarding, and containment timestamps were not supplied.

No additional timestamps have been invented to fill these gaps.

---

## 6. Post-Compromise Mailbox Investigation

The documented unauthorized Microsoft 365 session lasted approximately 16 minutes, from 10:03 AM to 10:19 AM.

During the session, the simulated investigation identified:

- Seven emails opened.
- Internal employee communications accessed.
- One customer invoice PDF accessed and downloaded.
- An unauthorized external inbox forwarding rule created.
- Two emails forwarded to an external address.
- A password-reset email for an internal expense application accessed.
- The password-reset link opened.

### Data Access and Exposure Assessment

| Activity | Assessment |
|---|---|
| Seven emails opened | Unauthorized mailbox access |
| Internal communications accessed | Internal information exposure |
| Customer invoice downloaded | Unauthorized document collection |
| Two emails forwarded externally | External email disclosure |
| Password-reset email accessed | Potential secondary account risk |
| Password-reset link opened | Potential additional access attempt |
| Successful expense-application login | Not identified |

The external forwarding of two emails represents documented external disclosure within the simulated scenario.

The customer invoice download establishes unauthorized collection of the document. However, the available information does not establish whether the invoice was subsequently transferred through another mechanism.

The detailed contents of the invoice and forwarded messages were not supplied for independent sensitivity assessment.

### Secondary Application Risk

The opened password-reset link created a potential risk to the employee's internal expense-application account.

However, no successful unauthorized login to that application was identified.

Opening a password-reset link does not independently establish that a password was changed or that the associated account was compromised.

Further investigation should examine:

- Password-reset activity.
- Authentication history.
- Active sessions.
- Account recovery changes.
- Application access records.
- Unauthorized expense or financial transactions.

### Scope Assessment

One compromised Microsoft 365 account was identified within the synthetic investigation.

No additional compromised accounts or successful unauthorized expense-application access were identified in the available scenario information.

---

## 7. MITRE ATT&CK Mapping

Observed and scenario-defined activity was mapped to relevant MITRE ATT&CK techniques.

| Technique | Name | Supporting Behavior |
|---|---|---|
| T1566.002 | Phishing: Spearphishing Link | Email contained a link to a fraudulent Microsoft 365 login page |
| T1621 | Multi-Factor Authentication Request Generation | Repeated MFA requests followed by user approval |
| T1078.004 | Valid Accounts: Cloud Accounts | Compromised cloud account used to access Microsoft 365 |
| T1114 | Email Collection | Unauthorized mailbox access and collection of email information |
| T1114.003 | Email Forwarding Rule | Unauthorized rule forwarded email to an external destination |

### T1566.002 — Spearphishing Link

The phishing email contained an embedded link directing recipients to a simulated credential-harvesting page.

### T1621 — Multi-Factor Authentication Request Generation

Multiple MFA requests were generated after credential submission. Two requests were denied before a third was approved, followed by successful authentication.

### T1078.004 — Valid Accounts: Cloud Accounts

The compromised Microsoft 365 account was used to obtain unauthorized access to cloud-based mailbox resources.

### T1114 — Email Collection

The unauthorized session accessed mailbox contents, internal communications, and a customer invoice attachment.

### T1114.003 — Email Forwarding Rule

An unauthorized inbox forwarding rule was created to forward incoming email to an external destination.

Two emails were documented as externally forwarded within the simulated investigation.

### Mapping Limitations

MITRE ATT&CK techniques were selected based on behaviors described in the scenario.

The mapping does not establish additional attacker techniques, persistence mechanisms, or exfiltration methods that are not supported by the available information.

---

## 8. Severity Assessment

**Final Incident Severity: High**

The incident was classified as High severity based on the following scenario findings:

- Credential theft.
- Repeated MFA requests followed by user approval.
- Successful unauthorized Microsoft 365 authentication.
- Unauthorized mailbox access.
- Creation of an external forwarding rule.
- Access to internal employee communications.
- Download of a customer invoice.
- External forwarding of two emails.
- Potential secondary application compromise.

### Business Impact

Potential organizational impacts include:

- Exposure of confidential internal communications.
- Exposure of customer or financial information.
- Business email compromise.
- Unauthorized access to additional applications.
- Financial or reputational harm.
- Additional phishing attempts originating from the compromised account.

These potential impacts should not be treated as confirmed outcomes without additional supporting evidence.

### Severity vs. Containment Status

Incident severity reflects the impact and risk associated with the security event.

Containment status describes whether actions have been taken to limit further unauthorized activity.

The incident remains High severity even after the simulated containment workflow because containment does not eliminate the impact of activity that already occurred.

---

## 9. Containment and Response

The following actions represent documented response procedures within the simulated investigation rather than actions performed against live systems.

### Simulated Immediate Containment

- Disable the compromised Microsoft 365 account.
- Initiate a password reset.
- Revoke active sessions and authentication tokens where supported.
- Preserve the unauthorized forwarding rule as evidence.
- Remove the unauthorized forwarding rule.

### Recommended Identity Remediation

- Review registered MFA methods.
- Investigate unauthorized authentication-method changes.
- Review account recovery information.
- Require secure credential remediation before restoring access.
- Evaluate phishing-resistant MFA options.
- Review suspicious session and token activity.

### Recommended Email Remediation

- Search for additional copies of the phishing message.
- Quarantine or remove the message from affected mailboxes.
- Review additional inbox rules and forwarding settings.
- Investigate suspicious mailbox delegation and permissions.
- Block relevant malicious indicators where appropriate.
- Preserve supporting evidence before remediation.

### Recommended Secondary Application Response

- Invalidate the expense-application password-reset link.
- Review the associated account's authentication activity.
- Secure the account as appropriate.
- Investigate unauthorized password changes or application access.
- Review potentially affected financial transactions.

### Recommended Recipient Follow-Up

- Investigate the second employee who clicked the phishing URL.
- Review relevant authentication and MFA activity.
- Determine whether additional recipients interacted with the campaign.
- Provide targeted phishing and MFA-awareness training after immediate response activities.

### Stakeholder Escalation

Appropriate stakeholders include:

- SOC and security leadership.
- Identity and access management teams.
- Microsoft 365 administrators.
- Incident response personnel.
- Legal, privacy, and compliance personnel as appropriate.
- Customer-data owners.
- Finance and expense-application owners.
- Relevant business leadership.

Any customer notification or regulatory reporting decision should follow organizational incident-response procedures and be based on a validated impact assessment.

---

## 10. Detection and Prevention Recommendations

The investigation identified opportunities to improve detection of similar incidents.

| Detection Opportunity | Recommended Monitoring |
|---|---|
| Credential Phishing | Lookalike sender domains, suspicious URLs, and authentication failures |
| Campaign Scoping | Matching sender, subject, URL, and recipient activity |
| MFA Fatigue | Repeated denied MFA requests followed by approval |
| Suspicious Authentication | Unfamiliar IP addresses, devices, and locations |
| Cloud Account Compromise | Suspicious authentication followed by unusual mailbox activity |
| External Forwarding | Creation or modification of external forwarding rules |
| Secondary Account Risk | Password-reset activity following suspected compromise |

### Preventive Security Controls

- Phishing-resistant MFA, such as FIDO2 security keys or supported passkeys.
- MFA number matching where push-based authentication remains in use.
- Conditional Access policies.
- Risk-based authentication controls.
- Restrictions on unauthorized external email forwarding.
- Email authentication and anti-phishing protections.
- User-reported phishing workflows.
- Security awareness and simulated phishing training.

These are proposed detection and prevention improvements. No production detection rules or security controls were deployed or tested as part of this project.

---

## 11. Evidence Limitations

This project demonstrates investigation methodology using synthetic email evidence and scenario-defined security events.

Important limitations include:

- Email headers are simplified synthetic records.
- Email authentication results were supplied by the scenario.
- No live domain reputation or domain-age verification was performed.
- No fraudulent login page was visited or executed.
- Campaign metrics are derived from the supplied scenario information.
- Raw campaign-delivery, URL-click, authentication, and mailbox audit logs were not supplied for independent validation.
- The exact credential-submission timestamp was not provided.
- Complete identity-session and token details were not available.
- Detailed customer invoice contents were not independently examined.
- The contents and sensitivity of the two forwarded emails were not independently verified.
- No successful unauthorized expense-application login was identified in the available information.
- Organization-wide compromise cannot be ruled out using the limited scenario information.
- Containment actions represent a simulated response workflow.

These limitations do not prevent the project from demonstrating SOC investigation methodology, but they define the scope of conclusions that can be supported.

---

## 12. Final Analyst Conclusion

A simulated credential-phishing campaign impersonating Microsoft 365 targeted 12 employees and directed recipients to a fraudulent credential-harvesting destination.

Two employees clicked the phishing URL, and one employee submitted credentials. The affected employee subsequently received multiple MFA requests, denied two requests, and approved a third.

Successful authentication from an unfamiliar source IP occurred nine seconds after the MFA approval.

The subsequent unauthorized session involved mailbox access, creation of an external forwarding rule, download of a customer invoice, external forwarding of two emails, and interaction with a password-reset link associated with an internal expense application.

The documented activity supports classification of the incident as a Microsoft 365 account compromise involving credential phishing and MFA abuse.

The simulated containment workflow addressed account access, credential remediation, session revocation, and removal of the unauthorized forwarding mechanism.

The incident remains High severity, with additional impact assessment and secondary application investigation recommended.

The available information does not establish successful compromise of the expense application, additional compromised Microsoft 365 accounts, or further exfiltration of the downloaded customer invoice.

---

## Key Lessons

This investigation demonstrated the importance of:

- Evaluating multiple phishing indicators rather than relying on a single indicator.
- Understanding SPF, DKIM, and DMARC authentication results.
- Recognizing lookalike domains and social engineering techniques.
- Documenting suspicious indicators safely.
- Treating missing threat-intelligence reputation as unknown rather than safe.
- Distinguishing credential phishing from subsequent account-compromise activity.
- Recognizing MFA fatigue as a post-credential-theft technique.
- Correlating authentication events using timestamps.
- Investigating beyond the initial phishing report.
- Distinguishing unauthorized data access from confirmed external disclosure.
- Separating confirmed evidence, analytical assessments, and potential risks.
- Separating incident severity from containment status.
- Mapping observed behaviors to MITRE ATT&CK techniques.
- Documenting evidence limitations and recommended follow-up actions.

---

## Related Documentation

- [Project Overview](../README.md)
- [Phishing Email Evidence & Technical Analysis](../evidence/phishing-email.md)
- [Formal Incident Report](../report/phishing-email-incident-report.pdf)
