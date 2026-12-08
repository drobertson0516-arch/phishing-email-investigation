# Phishing Email Evidence & Technical Analysis

## Case Information

| Field | Details |
|---|---|
| Organization | Northstar Financial Services (fictional) |
| Incident Type | Credential Phishing / Account Compromise |
| Date Observed | September 29, 2026 |
| Reported | 9:18 AM |
| Initial Reporter | Rachel Kim |
| Email Classification | Credential Phishing |

> **Training Disclaimer:** This project uses synthetic email evidence and security events for cybersecurity training. No production systems or live accounts were compromised. Indicators are provided for educational purposes and should not be visited or contacted.

---

## Reported Email

**From:** Microsoft Security `<security-alert@micros0ft-support.com>`  
**To:** Rachel Kim `<rkim@northstarfinancial.com>`  
**Subject:** `URGENT: Your Microsoft 365 Password Expires Today`  
**Date:** September 29, 2026, 9:12 AM

### Email Body

> Dear Rachel,
>
> Your Microsoft 365 password will expire today. Failure to verify your account will result in immediate suspension of email and Microsoft Teams access.
>
> To prevent service interruption, please verify your credentials immediately:
>
> **Verify Microsoft 365 Account**
>
> This verification must be completed within **30 minutes**.
>
> Microsoft 365 Security Team

### Embedded Link

**Visible Text:** `Verify Microsoft 365 Account`

**Destination (Defanged):** `hxxps://microsoft-accountverify[.]example/login`

The embedded URL directs the recipient to a domain that does not belong to the legitimate Microsoft authentication service.

The `.example` domain is reserved for documentation and is used here to represent a simulated credential-harvesting destination.

---

## Synthetic Email Headers

The following simplified headers represent the email evidence supplied for this investigation. They are not a complete production email header capture.

```text
Return-Path: <security-alert@micros0ft-support.com>
From: "Microsoft Security" <security-alert@micros0ft-support.com>
To: <rkim@northstarfinancial.com>
Subject: URGENT: Your Microsoft 365 Password Expires Today
Date: Tue, 29 Sep 2026 09:12:04 -0400
Message-ID: <847291@micros0ft-support.com>

Authentication-Results:
    spf=fail
    dkim=none
    dmarc=fail

Received:
    from mail.micros0ft-support.com (203.0.113.77)
    by mail.northstarfinancial.com
```

## Email Authentication Analysis

| Protocol | Result | Analyst Assessment |
|---|---|---|
| SPF | Fail | The sending server failed the envelope sender domain's authorization check. |
| DKIM | None | No DKIM signature was available for validation. |
| DMARC | Fail | Neither SPF nor DKIM provided a successful aligned authentication result. |

### Sender Policy Framework (SPF)

SPF checks whether a sending mail server is authorized to send email on behalf of the envelope sender domain.

The recorded SPF failure indicates that the sending server did not satisfy the domain's SPF authorization requirements.

### DomainKeys Identified Mail (DKIM)

DKIM uses cryptographic signatures to authenticate a signing domain and verify the integrity of signed message content.

The recorded result of `none` indicates that no DKIM signature was available for validation.

### Domain-based Message Authentication, Reporting and Conformance (DMARC)

DMARC evaluates whether successful SPF or DKIM authentication aligns with the visible From domain.

The recorded DMARC failure increases suspicion when correlated with the sender impersonation, suspicious URL, and credential solicitation.

Failed email authentication alone does not establish malicious intent. Authentication results should be evaluated alongside other available evidence.

---

## Sender and Domain Analysis

The sender uses the display name Microsoft Security while sending from:

`security-alert@micros0ft-support[.]com`

The domain substitutes the number zero for the letter O in Microsoft.

This is consistent with a lookalike-domain or typosquatting technique intended to make the sender appear associated with a trusted organization.

The visible display name does not establish the sender's identity or legitimacy.

## URL Analysis

| URL Component | Observation |
|---|---|
| Scheme | HTTPS |
| Hostname | `microsoft-accountverify[.]example` |
| Path | `/login` |
| Visible Link Text | Verify Microsoft 365 Account |
| Brand Impersonated | Microsoft 365 |
| Suspected Purpose | Credential Harvesting |

The hostname combines Microsoft branding with account-verification terminology to create an appearance of legitimacy.

The presence of HTTPS does not establish that a website is trustworthy.

Within the synthetic scenario, the destination represents a fraudulent Microsoft 365 login page designed to collect user credentials.

No live URL visitation, sandbox execution, DNS resolution, or external reputation lookup was performed.

---

## Social Engineering Analysis

| Technique | Evidence |
|---|---|
| Brand Impersonation | Microsoft Security display name and Microsoft 365 Security Team signature |
| Typosquatting | Substitution of zero for the letter O in the sender domain |
| Artificial Urgency | Requirement to verify credentials within 30 minutes |
| Fear-Based Manipulation | Threat of immediate suspension of email and Teams access |
| Personalization | Recipient addressed by first name |
| Credential Solicitation | Request to verify account credentials through an external link |

The combination of urgency, impersonation, and threatened service interruption is consistent with an attempt to influence the recipient into acting before independently verifying the message.

---

## Indicators of Compromise (IOCs)

The following indicators are documented for simulated investigation and correlation purposes.

| Indicator Type | Value (Defanged) | Context |
|---|---|---|
| Sender Address | `security-alert@micros0ft-support[.]com` | Suspicious sender |
| Sender Domain | `micros0ft-support[.]com` | Lookalike domain |
| Mail Server | `mail.micros0ft-support[.]com` | Synthetic sending infrastructure |
| Source IP | `203[.]0[.]113[.]77` | Synthetic sending IP |
| Destination Domain | `microsoft-accountverify[.]example` | Simulated phishing destination |
| Destination URL | `hxxps://microsoft-accountverify[.]example/login` | Simulated credential-harvesting URL |
| Message-ID | `847291@micros0ft-support[.]com` | Message correlation identifier |
| Email Subject | URGENT: Your Microsoft 365 Password Expires Today | Campaign search indicator |

The source IP belongs to the TEST-NET-3 documentation range, `203.0.113.0/24`.

The `.example` domain is reserved for documentation.

These indicators are not independently verified live threat intelligence. The sender's `.com` domain should not be assumed to be unregistered or malicious outside this synthetic scenario.

---

## MITRE ATT&CK Mapping

### T1566.002 — Phishing: Spearphishing Link

The reported email contains an embedded link directing the recipient to a simulated fraudulent Microsoft 365 login page.

The observed email characteristics are consistent with a phishing-link delivery technique intended to obtain unauthorized access through credential collection.

Additional MITRE ATT&CK techniques associated with authentication abuse and post-compromise activity are addressed in the investigation notes.

---

## Initial Analyst Assessment

The reported email was classified as credential phishing within the simulated investigation based on the following correlated indicators:

- Microsoft brand impersonation.
- Lookalike sender domain.
- Failed SPF authentication.
- Absence of a DKIM signature.
- Failed DMARC authentication.
- Suspicious external login destination.
- Artificial urgency and threatened service interruption.
- Direct solicitation of account credentials.

The email evidence supports escalation for campaign scoping and investigation of potential recipient interaction.

## Recommended Investigation Pivots

- Search email telemetry for matching sender addresses, domains, subjects, and URLs.
- Identify all recipients of the phishing campaign.
- Determine whether recipients clicked the embedded URL.
- Investigate potential credential submission using available evidence.
- Review authentication activity following recipient interaction.
- Investigate unexpected MFA requests and approvals.
- Review mailbox activity and inbox rules for affected accounts.
- Determine whether unauthorized access or external information disclosure occurred.
- Preserve relevant evidence before remediation.

## Evidence Limitations

- The email headers are simplified synthetic records rather than a complete raw email capture.
- Authentication results are supplied by the training scenario and were not independently reproduced.
- No live domain reputation, DNS, WHOIS, or URL sandbox analysis was performed.
- The fraudulent login page behavior is scenario-defined.
- Email evidence alone does not establish credential submission, successful account compromise, or data disclosure.
- Additional authentication, user-interaction, and mailbox evidence is required to establish incident scope and impact.

## Conclusion

The reported email demonstrates characteristics consistent with credential phishing, including brand impersonation, a lookalike sender domain, failed email authentication, social engineering, and a suspicious external login destination.

The initial email analysis provides a basis for further campaign scoping, authentication investigation, and account-compromise assessment.

## Related Documentation

- [Investigation Notes](../analysis/investigation-notes.md)
- [Incident Report](../report/phishing-email-incident-report.pdf)
- [Project Overview](../README.md)
