# SOC Brute Force Investigation

![Project](https://img.shields.io/badge/Project-SOC_Investigation-blue)
![Environment](https://img.shields.io/badge/Environment-Simulation-orange)
![Focus](https://img.shields.io/badge/Focus-Tier_1_SOC-purple)
![Severity](https://img.shields.io/badge/Severity-High-red)
![Status](https://img.shields.io/badge/Status-Under_Investigation-yellow)
![MITRE](https://img.shields.io/badge/MITRE_ATT%26CK-T1110-blue)

## Executive Summary

This project demonstrates a simulated Tier 1 Security Operations Center (SOC) investigation of suspicious authentication activity using synthetic Windows-style security logs.

Analysis of 28 authentication events identified 18 consecutive failed authentication attempts targeting a single user account from an unusual source IP address, followed by a successful authentication from the same source.

Further behavioral analysis identified exactly 22 seconds between each consecutive failed authentication attempt, supporting consideration of possible automated authentication activity.

The observed behavior is consistent with suspected brute-force activity. However, the available evidence does not establish that the successful authentication was unauthorized or that the account was compromised.

| Investigation Metric | Result |
|---|---:|
| Authentication Events Reviewed | 28 |
| User Accounts Reviewed | 4 |
| Unique Source IP Addresses | 5 |
| Successful Authentications | 10 |
| Failed Authentications | 18 |
| Accounts Targeted by Suspicious Failures | 1 |
| Suspicious Successful Authentications | 1 |
| Consistent Failure Intervals | 17 of 17 |
| Interval Between Failures | 22 seconds |
| Failed Authentication Duration | 6m 14s |
| Final Failure to Success | 56 seconds |
| Total Suspicious Sequence Duration | 7m 10s |
| Total Observation Window | 76 minutes |

**Incident Severity:** High

**Account Compromise:** Unconfirmed

**Recommended Disposition:** Escalate to Tier 2

**Investigation Status:** Under Investigation

**Core Competencies:** SOC Alert Triage · Authentication Log Analysis · Behavioral Analysis · Incident Investigation · MITRE ATT&CK · Incident Escalation

[View Incident Report](report/incident-report.pdf) | [Investigation Notes](analysis/investigation-notes.md) | [Authentication Logs](logs/auth.log)

---

## Training Disclaimer

This project uses synthetic authentication records created solely for cybersecurity training and portfolio purposes.

No real users, production systems, or actual security incidents were investigated.

The authentication records are simplified Windows-style security events rather than native Windows Security event exports.

All response and containment activities are recommendations. No real accounts were disabled, passwords reset, or sessions revoked.

The public IP address included in the synthetic dataset is not attributed to any real-world malicious activity, organization, or geographic location.

---

## Investigation Objectives

- Perform initial SOC triage of suspicious authentication activity.
- Analyze successful and failed authentication events.
- Interpret Windows Security Event IDs.
- Identify affected accounts and suspicious source IP addresses.
- Establish an accurate incident timeline.
- Compare suspicious activity with previously observed authentication behavior.
- Identify behavioral patterns and consistent retry intervals.
- Evaluate possible credential attack techniques.
- Distinguish confirmed evidence from analytical assumptions.
- Assess incident severity and analytical confidence.
- Map suspected activity to MITRE ATT&CK.
- Develop appropriate containment and investigation recommendations.
- Prepare an evidence-based Tier 2 escalation handoff.
- Document findings in a professional incident report.

---

## SOC Investigation Workflow

```mermaid
flowchart TD
    A[Review Authentication Logs] --> B[Identify Suspicious Activity]
    B --> C[Validate Events and Scope]
    C --> D[Reconstruct Timeline]
    D --> E[Compare Observed Baseline]
    E --> F[Analyze Behavioral Patterns]
    F --> G[Evaluate Attack Classification]
    G --> H{Account Compromise Confirmed?}
    H -->|Yes| I[Coordinate Incident Response]
    H -->|Insufficient Evidence| J[Escalate for Further Investigation]
    I --> K[Document Findings and Actions]
    J --> K
```

The investigation emphasizes evidence-based decision-making rather than automatically classifying suspicious authentication activity as a confirmed security breach.

---

## Evidence Source

The primary evidence source is the supplied synthetic authentication log:

[logs/auth.log](logs/auth.log)

The dataset contains the following fields:

| Field | Description |
|---|---|
| Timestamp | Recorded authentication event time |
| Event ID | Windows-style security event identifier |
| Username | Account associated with the authentication attempt |
| Source IP | Recorded authentication source address |
| Result | Successful or failed authentication |

### Observation Window

- Date: September 18, 2026
- First recorded event: 09:03:00
- Last recorded event: 10:19:00
- Total observation period: 76 minutes
- Time zone: Not supplied

### Windows Security Event Analysis

| Event ID | Description | Count |
|---|---|---:|
| 4624 | Successful account logon | 10 |
| 4625 | Failed account logon | 18 |
| Total | | 28 |

All event identifiers were consistent with their corresponding authentication result fields.

---

## Authentication Activity by Account

| Account | Successful | Failed | Total |
|---|---:|---:|---:|
| jlee | 3 | 18 | 21 |
| mgarcia | 3 | 0 | 3 |
| arivera | 2 | 0 | 2 |
| tnguyen | 2 | 0 | 2 |
| Total | 10 | 18 | 28 |

### Key Observations

- The jlee account represented 75% of all authentication events.
- All 18 failed authentication attempts targeted jlee.
- No failed authentication attempts were recorded for the other three accounts.
- Only jlee exhibited the suspicious failure-to-success pattern.
- The overall authentication failure rate was 64.3%.

These findings are limited to the supplied dataset and do not establish the security status of accounts outside the observation window.

---

## Source IP Analysis

| Source IP | Account | Successful | Failed | Address Type |
|---|---|---:|---:|---|
| 10.10.20.15 | jlee | 2 | 0 | Private |
| 10.10.20.22 | mgarcia | 3 | 0 | Private |
| 10.10.20.31 | arivera | 2 | 0 | Private |
| 10.10.20.44 | tnguyen | 2 | 0 | Private |
| 185.77.12.44 | jlee | 1 | 18 | Public |

All nine authentication events originating from private IP addresses were successful.

The public source IP accounted for all 18 failed authentication attempts and one subsequent successful authentication.

The difference between the previously observed private source IP and the public source IP warranted investigation but did not independently establish malicious activity.

---

## Incident Timeline

All timestamps are presented as recorded in the supplied synthetic log.

| Time | Event |
|---|---|
| 09:03:00 | jlee successfully authenticates from 10.10.20.15 |
| 09:27:00 | jlee successfully authenticates again from 10.10.20.15 |
| 09:49:00 | Last observed successful authentication before suspicious sequence |
| 09:55:00 | First failed jlee authentication from 185.77.12.44 |
| 09:55:00–10:01:14 | 18 consecutive failed authentication attempts |
| 10:01:14 | Final failed authentication attempt |
| 10:02:10 | Successful jlee authentication from 185.77.12.44 |
| 10:07:00 | Successful arivera authentication from previously observed private IP |
| 10:12:00 | Successful tnguyen authentication from previously observed private IP |
| 10:19:00 | Successful mgarcia authentication from previously observed private IP |

No additional jlee authentication events were recorded after the suspicious successful authentication within the supplied dataset.

### Suspicious Authentication Sequence

```mermaid
flowchart LR
    A["09:55:00<br/>First Failure"] --> B["18 Failed Attempts<br/>22-Second Intervals"]
    B --> C["10:01:14<br/>Final Failure"]
    C -->|"56 seconds"| D["10:02:10<br/>Successful Authentication"]
    D --> E["Further Investigation Required"]
```

---

## Behavioral Pattern Analysis

Analysis of the timestamps identified a consistent retry pattern throughout the suspicious authentication sequence.

All 17 intervals between consecutive failed authentication attempts were exactly 22 seconds.

### Timing Calculations

| Measurement | Calculation | Result |
|---|---|---|
| Consecutive Failure Intervals | 18 events minus 1 | 17 |
| Failed Authentication Duration | 17 intervals × 22 seconds | 374 seconds |
| Final Failure to Success | 10:02:10 minus 10:01:14 | 56 seconds |
| Total Suspicious Sequence | 374 + 56 seconds | 430 seconds |

The failed authentication sequence lasted 6 minutes and 14 seconds.

The complete suspicious authentication sequence lasted 7 minutes and 10 seconds.

### Analytical Significance

The regular retry intervals are compatible with possible automated authentication attempts.

However, consistent timing does not independently prove malicious automation.

Legitimate applications, services, scheduled retries, or stored credentials may also produce repeated authentication failures at regular intervals.

The timing pattern is therefore treated as an additional behavioral indicator rather than definitive proof of an automated attack.

---

## Baseline Comparison

Two earlier successful authentication events for jlee originated from 10.10.20.15.

The suspicious authentication sequence originated from 185.77.12.44.

This represents a deviation from the previously observed authentication activity within the supplied dataset.

Potential explanations requiring additional investigation include:

- Unauthorized authentication activity.
- Authorized remote access.
- Corporate VPN usage.
- Legitimate automated authentication retries.
- Stale application or service credentials.
- Changes in authentication infrastructure.

The limited observation window does not establish a comprehensive long-term authentication baseline.

---

## Attack Classification

### Suspected Brute Force

The repeated authentication failures targeting a single account, followed by successful authentication from the same source IP, are consistent with possible brute-force activity.

### Possible Password Guessing

Password guessing represents a possible explanation because the observed authentication failures repeatedly targeted one account.

However, attempted passwords and authentication failure reason codes were not supplied.

The specific credential attack method cannot be confirmed.

### Password Spraying

The available evidence does not support a password-spraying classification because the suspicious authentication failures targeted only one observed account.

Password spraying typically involves attempting one or a small number of commonly used passwords against multiple accounts.

Activity outside the supplied observation window remains unknown.

### Account Compromise

The successful authentication is suspicious but does not independently establish that:

- The account owner did not authorize the login.
- An attacker obtained valid credentials.
- A brute-force attack succeeded.
- Unauthorized system or data access occurred.

Additional evidence is required before confirming account compromise.

---

## MITRE ATT&CK Mapping

| Technique ID | Technique | Assessment |
|---|---|---|
| T1110 | Brute Force | Suspected |
| T1110.001 | Password Guessing | Possible sub-technique |

### T1110 — Brute Force

The observed sequence of repeated authentication failures against the same account is consistent with suspected brute-force activity.

### T1110.001 — Password Guessing

The single-account authentication pattern supports consideration of password guessing as a possible sub-technique.

The available evidence does not establish that passwords were guessed or that a credential attack succeeded.

### Conditional Mapping — T1078 Valid Accounts

T1078 should only be considered if further investigation establishes malicious use of valid credentials.

A successful authentication alone does not establish unauthorized account use.

---

## Evidence-Based Assessment

### Confirmed Within the Synthetic Dataset

- 28 authentication events were recorded.
- Four user accounts were observed.
- All 18 failed authentications targeted jlee.
- All failures originated from the same source IP.
- All 17 consecutive failure intervals were exactly 22 seconds.
- A successful authentication occurred from the same source IP.
- The successful authentication occurred 56 seconds after the final failure.
- The source IP differed from previously observed successful jlee authentication activity.

### Supported Analytical Conclusions

- The authentication sequence is suspicious.
- The pattern is consistent with possible brute-force activity.
- Password guessing is a possible sub-technique.
- Automated authentication attempts are a possible explanation.
- Further investigation and escalation are warranted.

### Not Established by Available Evidence

- Confirmed account compromise.
- Successful password guessing.
- Unauthorized use of valid credentials.
- Malicious ownership of the source IP.
- Attacker identity or geographic location.
- Unauthorized post-authentication activity.
- Data access or exfiltration.
- Lateral movement.
- Persistence.
- Additional compromised accounts.

---

## Incident Severity and Analyst Confidence

| Assessment Area | Determination |
|---|---|
| Incident Category | Suspicious Authentication Activity |
| Incident Severity | High |
| Confidence in Observed Authentication Anomaly | High |
| Suspected Attack Classification | Brute Force |
| Account Compromise | Unconfirmed |
| Business Impact | Unknown |
| Containment Status | Not Documented |
| Investigation Status | Under Investigation |
| Recommended Disposition | Escalate to Tier 2 |

The High severity classification is retained from the original incident report because a suspicious successful authentication followed repeated failures.

This represents a case-specific analyst judgment rather than a classification validated against an organizational severity matrix.

Confidence in the observed authentication anomaly is separate from confidence that an actual account compromise occurred.

---

## Recommended Incident Response

### Immediate Triage and Containment

1. Preserve relevant authentication logs and obtain native security event records.
2. Escalate the incident to a Tier 2 SOC analyst.
3. Contact the account owner through a trusted communication channel.
4. Determine whether the successful authentication was authorized.
5. Coordinate temporary account restrictions according to organizational policy and risk.
6. Reset potentially compromised credentials where appropriate.
7. Revoke active sessions or authentication tokens where supported.
8. Review MFA status and authentication methods where applicable.

Urgent containment should not be delayed if additional evidence indicates an active compromise.

### Additional Investigation

- Review native Windows Security Event 4624 and 4625 records.
- Identify destination systems and logon types.
- Review authentication failure status and substatus codes.
- Identify authentication protocols and packages.
- Correlate identity, endpoint, and network telemetry.
- Review VPN and remote-access records.
- Investigate account activity following the successful authentication.
- Search for related activity involving other accounts and systems.
- Determine whether unauthorized access or business impact occurred.

### Recovery and Prevention

- Validate that any unauthorized access has been terminated.
- Restore account access according to organizational procedures.
- Require MFA for supported authentication paths where appropriate.
- Review account lockout policies.
- Review authentication monitoring coverage.
- Consider detection rules for repeated failures followed by successful authentication.
- Document response actions and closure evidence.

These actions represent recommendations rather than completed containment or recovery activities.

---

## Tier 2 Escalation Handoff

| Field | Details |
|---|---|
| Incident | Suspected Brute-Force Authentication Activity |
| Priority | High |
| Affected Account | jlee |
| Suspicious Source IP | 185.77.12.44 |
| Date | September 18, 2026 |
| Relevant Time Window | 09:55:00–10:02:10 |
| Failed Authentication Attempts | 18 |
| Retry Interval | 22 seconds |
| Subsequent Successful Authentication | 10:02:10 |
| Account Compromise | Unconfirmed |
| Current Status | Under Investigation |

### Escalation Summary

The jlee account experienced 18 consecutive failed authentication attempts from a single source IP address.

All consecutive failures occurred at exactly 22-second intervals.

A successful authentication from the same source occurred 56 seconds after the final failure.

The source IP differed from the two previously observed successful authentications for the affected account.

### Reason for Escalation

The suspicious successful authentication introduces the possibility of unauthorized account access.

The supplied authentication records are insufficient to confirm account compromise or determine subsequent activity.

### Requested Tier 2 Actions

- Validate whether the successful authentication was authorized.
- Identify the affected destination system.
- Correlate additional identity, endpoint, network, and remote-access telemetry.
- Investigate post-authentication activity.
- Determine whether additional accounts or systems were affected.
- Coordinate appropriate containment.
- Assess business impact.
- Document the final incident disposition.

---

## Skills Demonstrated

- Tier 1 SOC alert triage
- Security log analysis
- Windows Security Event ID interpretation
- Authentication event analysis
- Incident scoping
- Timeline reconstruction
- Behavioral pattern analysis
- Authentication baseline comparison
- Source IP analysis
- Credential attack classification
- MITRE ATT&CK mapping
- Incident severity assessment
- Analytical confidence assessment
- Evidence-based decision-making
- Incident response planning
- Containment recommendations
- Tier 2 escalation documentation
- Technical incident reporting
- Technical and executive communication

---

## Evidence Limitations

The supplied synthetic dataset does not include:

- Native Windows Security event exports.
- Destination hosts.
- Logon types.
- Authentication failure reason codes.
- Authentication protocols.
- MFA status.
- Device identifiers.
- Session identifiers.
- Time-zone information.
- User confirmation.
- Endpoint telemetry.
- VPN or remote-access records.
- Post-authentication activity.
- Long-term authentication history.
- Completed containment records.

These limitations prevent confirmation of account compromise, attacker attribution, specific credential attack methods, and post-authentication impact.

No real-world IP reputation or geographic attribution was performed.

---

## Technical References

- [MITRE ATT&CK — T1110 Brute Force](https://attack.mitre.org/techniques/T1110/)
- [MITRE ATT&CK — T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK — T1110.003 Password Spraying](https://attack.mitre.org/techniques/T1110/003/)
- [MITRE ATT&CK — T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [Microsoft — Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Microsoft — Event 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)

---

## Repository Structure

```text
soc-brute-force-investigation/
├── README.md
├── analysis/
│   └── investigation-notes.md
├── logs/
│   └── auth.log
└── report/
    └── incident-report.pdf
```

## Project Documentation

| Document | Description |
|---|---|
| [Authentication Logs](logs/auth.log) | Original synthetic authentication evidence |
| [SOC Investigation Notes](analysis/investigation-notes.md) | Detailed log analysis, behavioral patterns, attack classification, and escalation handoff |
| [Full SOC Incident Report](report/incident-report.pdf) | Formal incident assessment, findings, timeline, and response recommendations |

---

## Key Lessons

This investigation reinforced several important SOC analyst principles:

- Repeated authentication failures should be evaluated in context.
- Timing patterns can provide additional behavioral indicators.
- Successful authentication does not automatically establish account compromise.
- Limited authentication history should not be treated as a comprehensive baseline.
- Brute force and password spraying represent different credential attack patterns.
- Attack classifications should reflect the available evidence.
- Incident severity and analytical confidence are separate considerations.
- Effective SOC escalation requires clear and actionable documentation.
- Recommended response actions should not be represented as completed actions.
- Evidence limitations should be documented before reaching conclusions.

---

## Final Assessment

This simulated Tier 1 SOC investigation identified a suspicious authentication sequence involving 18 consecutive failed authentication attempts followed by a successful authentication from the same source IP.

The consistent 22-second retry intervals provided an additional behavioral indicator supporting consideration of possible automated authentication activity.

Although the observed pattern is consistent with suspected brute-force activity, the available evidence does not establish that the account was compromised.

The incident remains High severity and Under Investigation, with escalation to Tier 2 recommended.

This project demonstrates structured SOC investigation methodology, analytical reasoning, evidence-based decision-making, and professional incident documentation within a synthetic cybersecurity training environment.
