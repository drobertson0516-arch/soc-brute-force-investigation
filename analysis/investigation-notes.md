# SOC Investigation Notes

## Case Information

| Field | Details |
|---|---|
| Incident Type | Suspected Brute-Force Authentication Activity |
| Date Observed | September 18, 2026 |
| Severity | High |
| Investigation Status | Under Investigation |
| Affected Account | jlee |
| Suspicious Source IP | 185.77.12.44 |
| Account Compromise | Unconfirmed |
| Recommended Disposition | Escalate to Tier 2 |
| Containment Status | Not Documented |

> **Training Disclaimer:** This investigation uses synthetic authentication records created for cybersecurity training and portfolio purposes. No real users, systems, or production incidents were investigated.

---

## 1. Initial Triage

Review of the supplied authentication log identified repeated failed authentication attempts targeting the jlee account.

The failures originated from a single source IP address and were followed by a successful authentication from that same address.

The combination of repeated failures, regular retry intervals, a change from previously observed source IP addresses, and a subsequent successful authentication warranted further investigation.

---

## 2. Evidence Reviewed

**Evidence Source:** `logs/auth.log`

The dataset contains simplified synthetic authentication records with the following fields:

- Timestamp
- Windows Security Event ID
- Username
- Source IP address
- Authentication result

### Dataset Summary

| Metric | Result |
|---|---:|
| Total Authentication Events | 28 |
| Successful Authentications | 10 |
| Failed Authentications | 18 |
| Unique User Accounts | 4 |
| Unique Source IP Addresses | 5 |
| Observation Window | 76 minutes |
| Overall Failure Rate | 64.3% |

The observation window extends from 09:03:00 through 10:19:00 on September 18, 2026.

The time zone was not supplied.

### Windows Security Event IDs

| Event ID | Description | Count |
|---|---|---:|
| 4624 | Successful account logon | 10 |
| 4625 | Failed account logon | 18 |

All event identifiers were consistent with their corresponding authentication result fields.

The records are simplified synthetic log entries rather than native Windows Security event exports.

---

## 3. Authentication Activity by Account

| Account | Successful | Failed | Total |
|---|---:|---:|---:|
| jlee | 3 | 18 | 21 |
| mgarcia | 3 | 0 | 3 |
| arivera | 2 | 0 | 2 |
| tnguyen | 2 | 0 | 2 |
| Total | 10 | 18 | 28 |

The jlee account represented:

- 75% of all authentication events.
- 100% of failed authentication events.
- The only account exhibiting the suspicious failure-to-success pattern.

No comparable authentication anomaly was observed for the other three accounts within the supplied dataset.

This does not establish that those accounts were uncompromised outside the observation window.

---

## 4. Source IP Analysis

| Source IP | Account | Successful | Failed | Address Type |
|---|---|---:|---:|---|
| 10.10.20.15 | jlee | 2 | 0 | Private |
| 10.10.20.22 | mgarcia | 3 | 0 | Private |
| 10.10.20.31 | arivera | 2 | 0 | Private |
| 10.10.20.44 | tnguyen | 2 | 0 | Private |
| 185.77.12.44 | jlee | 1 | 18 | Public |

All nine authentication events originating from private IP addresses were successful.

The public source IP accounted for all 18 failed authentication attempts and one subsequent successful authentication.

No real-world IP reputation, geographic location, or malicious ownership is attributed to the public IP because the dataset is synthetic.

---

## 5. Authentication Timeline

All timestamps are presented as recorded in the supplied log.

| Time | Event |
|---|---|
| 09:03:00 | jlee successfully authenticates from 10.10.20.15 |
| 09:27:00 | jlee successfully authenticates again from 10.10.20.15 |
| 09:49:00 | Last observed successful authentication before the suspicious sequence |
| 09:55:00 | First failed jlee authentication from 185.77.12.44 |
| 09:55:00–10:01:14 | 18 failed authentication attempts |
| 10:01:14 | Final failed authentication attempt |
| 10:02:10 | Successful jlee authentication from 185.77.12.44 |
| 10:07:00 | Successful arivera authentication from previously observed private IP |
| 10:12:00 | Successful tnguyen authentication from previously observed private IP |
| 10:19:00 | Successful mgarcia authentication from previously observed private IP |

No additional jlee authentication events were recorded after the suspicious successful authentication within the supplied dataset.

---

## 6. Behavioral Pattern Analysis

### Suspicious Authentication Metrics

| Metric | Result |
|---|---|
| Failed Authentication Attempts | 18 |
| Suspicious Successful Authentications | 1 |
| Total Events in Suspicious Sequence | 19 |
| First Failed Authentication | 09:55:00 |
| Final Failed Authentication | 10:01:14 |
| Successful Authentication | 10:02:10 |
| Failed Authentication Duration | 6 minutes, 14 seconds |
| Final Failure to Success | 56 seconds |
| Total Suspicious Sequence Duration | 7 minutes, 10 seconds |
| Interval Between Consecutive Failures | 22 seconds |
| Consistent Failure Intervals | 17 of 17 |

### Timing Analysis

All consecutive failed authentication attempts were separated by exactly 22 seconds.

Calculation:

- 18 failed authentication events produce 17 intervals.
- 17 intervals multiplied by 22 seconds equals 374 seconds.
- 374 seconds equals 6 minutes and 14 seconds.

The consistent retry interval is compatible with possible automated authentication attempts.

However, regular retry timing alone does not prove malicious automation. Legitimate applications, services, or scheduled authentication retries may also produce consistent intervals.

---

## 7. Baseline Comparison

Two earlier successful authentications for jlee originated from 10.10.20.15.

The suspicious authentication sequence originated from 185.77.12.44.

This represents a deviation from the previously observed authentication behavior within the supplied dataset.

Additional investigation would be necessary to establish whether the public source IP was associated with:

- Authorized remote access.
- A corporate VPN.
- A legitimate application or service.
- A change in authentication infrastructure.
- Unauthorized authentication activity.

The limited observation window does not establish a comprehensive long-term user baseline.

---

## 8. Attack Classification

### Suspected Brute Force

The repeated failed authentication attempts against a single account followed by a successful authentication from the same source are consistent with suspected brute-force activity.

### Possible Password Guessing

Password guessing is a possible explanation because the observed failures repeatedly targeted the same account.

However, the supplied logs do not contain attempted passwords or authentication failure reason codes.

The specific credential attack method cannot be confirmed.

### Password Spraying

The supplied evidence does not support a password-spraying classification because the suspicious authentication failures targeted only one observed account.

Password spraying typically involves attempts against multiple accounts using one or a small number of commonly used passwords.

Activity outside the supplied dataset remains unknown.

### Alternative Explanations

Other possible explanations include:

- Legitimate automated authentication retries.
- Stale credentials stored by an application or service.
- Repeated user authentication errors.
- Authorized remote authentication following unsuccessful attempts.

These alternatives require additional evidence to evaluate.

---

## 9. MITRE ATT&CK Mapping

| Technique | Name | Assessment |
|---|---|---|
| T1110 | Brute Force | Suspected |
| T1110.001 | Password Guessing | Possible sub-technique |

### T1110 — Brute Force

The observed authentication pattern is consistent with potential brute-force activity involving repeated failures against the same account.

### T1110.001 — Password Guessing

The repeated single-account authentication failures support consideration of password guessing as a possible sub-technique.

The available evidence does not independently establish that passwords were guessed or that a credential attack succeeded.

### Additional Mapping Considerations

T1078 — Valid Accounts should only be considered if further investigation establishes unauthorized use of valid credentials.

A successful authentication alone does not establish malicious use of an account.

---

## 10. Confirmed Evidence and Analytical Conclusions

### Confirmed Within the Synthetic Dataset

- 28 authentication events were recorded.
- Four user accounts were observed.
- All 18 failed authentications targeted jlee.
- All failures originated from 185.77.12.44.
- All 17 consecutive failure intervals were exactly 22 seconds.
- A successful authentication occurred from the same source IP.
- The successful authentication occurred 56 seconds after the final failure.
- The source IP differed from previously observed successful jlee authentication activity.

### Supported Analytical Conclusions

- The authentication sequence is suspicious.
- The pattern is consistent with possible brute-force activity.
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

## 11. Severity and Analyst Confidence

| Assessment | Determination |
|---|---|
| Incident Severity | High |
| Confidence in Observed Authentication Anomaly | High |
| Brute-Force Classification | Suspected |
| Account Compromise | Unconfirmed |
| Business Impact | Unknown |
| Investigation Status | Under Investigation |
| Recommended Escalation | Tier 2 SOC Analyst |

The High severity classification is retained from the original incident report because a suspicious successful authentication followed repeated failures.

This represents a case-specific analyst judgment rather than a classification validated against an organizational severity matrix.

Confidence in the observed authentication pattern does not establish confidence that an actual compromise occurred.

---

## 12. Recommended Incident Response

### Immediate Triage and Containment

1. Preserve the supplied authentication logs and obtain relevant native event records.
2. Escalate the incident to a Tier 2 SOC analyst.
3. Contact the account owner through a trusted communication channel.
4. Determine whether the successful authentication was recognized and authorized.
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
- Review endpoint and identity telemetry.
- Investigate VPN and remote-access records.
- Review account activity following the successful authentication.
- Search for related authentication activity involving other accounts and systems.
- Determine whether unauthorized access or business impact occurred.

### Recovery and Prevention

- Validate that any unauthorized access has been terminated.
- Restore account access according to organizational procedures.
- Require MFA for supported authentication paths where appropriate.
- Review account lockout and authentication monitoring policies.
- Consider detection rules for repeated failures followed by successful authentication.
- Document response actions and closure evidence.

These actions are recommendations. The supplied scenario does not document completed containment or recovery activities.

---

## 13. Tier 2 Escalation Handoff

**Incident:** Suspected brute-force authentication activity

**Priority:** High

**Affected Account:** jlee

**Suspicious Source IP:** 185.77.12.44

**Relevant Time Window:** September 18, 2026, 09:55:00–10:02:10

**Summary:**

The affected account experienced 18 consecutive failed authentication attempts from a single source IP. All consecutive failures occurred at 22-second intervals.

A successful authentication from the same source occurred 56 seconds after the final failure.

The source IP differed from the two earlier successful authentications observed for the affected account.

**Reason for Escalation:**

The suspicious successful authentication introduces the possibility of unauthorized account access. The available evidence is insufficient to confirm compromise or determine subsequent activity.

**Requested Tier 2 Actions:**

- Validate whether the successful authentication was authorized.
- Correlate identity, endpoint, network, and remote-access telemetry.
- Determine the affected destination system.
- Investigate post-authentication activity.
- Assess whether additional accounts or systems were affected.
- Coordinate containment where appropriate.
- Determine business impact.
- Document the final incident disposition.

**Current Status:** Under Investigation

---

## 14. Evidence Limitations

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
- VPN or remote-access logs.
- Post-authentication activity.
- Long-term authentication history.
- Completed containment records.

These limitations prevent confirmation of account compromise, attacker attribution, specific credential attack methods, and post-authentication impact.

---

## 15. Analyst Conclusion

The investigation identified a suspicious authentication sequence involving 18 consecutive failed authentication attempts against the jlee account, followed by a successful authentication from the same source IP.

All consecutive failures occurred at exactly 22-second intervals, supporting consideration of possible automated authentication activity.

The observed pattern is consistent with suspected brute-force activity, with password guessing representing a possible sub-technique.

However, the available authentication records do not establish that the successful authentication was unauthorized or that the account was compromised.

The incident remains High severity and Under Investigation, with escalation to Tier 2 recommended.

---

## Technical References

- [MITRE ATT&CK — T1110 Brute Force](https://attack.mitre.org/techniques/T1110/)
- [MITRE ATT&CK — T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK — T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [Microsoft — Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Microsoft — Event 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)

---

## Key Lessons

- Repeated authentication failures should be evaluated in context.
- Timing patterns can provide additional behavioral indicators.
- Successful authentication does not automatically establish account compromise.
- Limited authentication history should not be treated as a comprehensive baseline.
- Attack classifications should reflect available evidence.
- Incident severity and analytical confidence are separate considerations.
- Tier 1 analysts should provide clear evidence-based escalation handoffs.
- Recommended response actions should not be represented as completed actions.
- Evidence limitations should be documented before reaching conclusions.
