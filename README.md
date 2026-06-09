# 🖥️ RDP Brute-Force Attack Investigation

## Overview

This project demonstrates a SOC analyst workflow for investigating suspicious Remote Desktop Protocol (RDP) authentication activity using Splunk.

The objective is to identify brute-force attacks, analyze authentication logs, detect successful compromises after repeated failures, and document findings using a structured incident investigation process.

---

## Objectives

* Detect failed RDP login attempts
* Identify brute-force attack patterns
* Analyze source IP activity
* Investigate targeted user accounts
* Detect successful logins after multiple failures
* Create Splunk detection queries and alerts
* Map findings to MITRE ATT&CK

---

## Dataset

The dataset contains simulated Windows authentication events including:

* Event ID 4625 (Failed Login)
* Event ID 4624 (Successful Login)
* Logon Type 10 (Remote Desktop Protocol)

---

## Tools Used

* Splunk Enterprise
* Windows Authentication Logs
* CSV Data Source
* MITRE ATT&CK Framework

---

## Investigation Process

### 1. Log Ingestion

Imported authentication logs into Splunk using a dedicated index.

### 2. Failed Login Analysis

Identified repeated Event ID 4625 entries associated with RDP authentication failures.

### 3. Source IP Investigation

Analyzed source IP addresses responsible for excessive authentication attempts.

### 4. User Targeting Analysis

Determined which accounts were being targeted by the attacker.

### 5. Brute-Force Detection

Investigated IP addresses generating multiple failed authentication attempts.

### 6. Success After Failure Analysis

Correlated successful logins (Event ID 4624) occurring after repeated failures to identify potential account compromise.

### 7. Threat Hunting

Performed broader hunting activities to identify suspicious authentication behavior across the environment.

### 8. Alert Creation

Created a Splunk alert to detect excessive failed RDP authentication attempts.

---

## Sample SPL Queries

### Failed RDP Logins

```spl
index=rdp eventcode=4625 logon_type=10
```

### Source IP Analysis

```spl
index=rdp eventcode=4625
| stats count by src_ip
| sort - count
```

### Brute Force Detection

```spl
index=rdp eventcode=4625
| stats count by src_ip
| where count > 5
```

### Threat Hunting Query

```spl
index=rdp logon_type=10 (eventcode=4625 OR eventcode=4624)
| stats count values(eventcode) by src_ip user
| sort - count
```

---

## Findings

* Multiple failed RDP authentication attempts were identified from a single source IP.
* Administrative accounts were targeted.
* Repeated failed logins were followed by a successful authentication event.
* Activity is consistent with brute-force attack behavior.
* The attack may have resulted in unauthorized account access.

---

## MITRE ATT&CK Mapping

| Technique            | ID        |
| -------------------- | --------- |
| Brute Force          | T1110     |
| Remote Services: RDP | T1021.001 |
| Valid Accounts       | T1078     |

---

## Recommendations

* Enable Multi-Factor Authentication (MFA)
* Restrict RDP access using firewall rules
* Implement account lockout policies
* Monitor failed authentication activity
* Investigate suspicious source IP addresses
* Review privileged account usage

---

## Skills Demonstrated

* SOC Monitoring
* Incident Response
* Threat Hunting
* Splunk SPL
* Windows Security Event Analysis
* Authentication Monitoring
* Brute-Force Detection
* MITRE ATT&CK Mapping

---

## Author

Muhammad Talha

Cybersecurity Student | SOC Analyst in Progress | Splunk Enthusiast
