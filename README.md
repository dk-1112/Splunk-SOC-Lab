# Splunk Security Operations Lab

## Overview
Built practical Splunk dashboards and searches for SOC threat detection and monitoring. Real hands-on experience with SIEM log analysis and security event investigation.

## Skills Demonstrated
- **Splunk Query Language (SPL)** - Complex log analysis queries
- **SIEM Platform** - Splunk Cloud administration and dashboard creation
- **Log Analysis & Threat Detection** - Security monitoring and anomaly detection
- **Dashboard Creation** - Real-time security monitoring dashboards
- **Incident Investigation** - Analyzing security events and patterns

## Projects Completed

### 1. Log Level Severity Monitoring Dashboard
**Objective:** Track system logs by severity level to detect anomalies

**Search Query:**
```spl
index=_internal earliest=-24h
| stats count by log_level
| sort - count
```

**Key Findings:**
- INFO: 568,476 events
- ERROR: 4,694 events  
- WARN: 2,931 events
- WARNING: 26 events

**Use Case in SOC:** Sudden spike in ERROR logs indicates system issues or potential security incident. WARN and WARNING events need immediate investigation.

---

### 2. System Activity & Host Monitoring Report
**Objective:** Identify which systems are generating the most logs

**Search Query:**
```spl
index=_internal earliest=-24h
| stats count by host
| sort - count
```

**Use Case in SOC:** 
- Identifies overly verbose systems for troubleshooting
- Detects compromised systems sending unusual log volumes
- Baseline comparison for detecting anomalies

---

### 3. Data Volume Analysis (Exfiltration Detection)
**Objective:** Monitor data throughput to detect potential data exfiltration

**Search Query:**
```spl
index=_internal group=thruput earliest=-24h
| stats sum(kb) as total_kb by hostname
| sort - total_kb
```
### 4. Sourcetype Distribution Analysis
**Objective:** Identify which log types dominate your system

**Search Query:**
```spl
index=_internal earliest=-24h
| stats count by sourcetype
| top 10 sourcetype
```

**Use Case in SOC:** Identifies which systems/applications are generating the most logs. Helps prioritize monitoring.

---

### 5. System Comparison Report
**Objective:** Compare event volume across different hosts

**Search Query:**
```spl
index=_internal earliest=-24h
| stats count by host
| sort - count
```

**Use Case:** Detects which systems need more attention and monitoring resources.

---

### 6. Error Spike Detection
**Objective:** Identify when error rates exceed baseline

**Search Query:**
```spl
index=_internal earliest=-24h log_level=ERROR
| stats count as error_count
| eval baseline=100
| eval alert=if(error_count > baseline, "HIGH", "NORMAL")
```

**Use Case in SOC:** Alerts when error rates spike, indicating potential incident or system failure.
**Use Case in SOC:**
- Detects unusual data transfers that may indicate breach
- Identifies systems sending abnormal amounts of data
- Early warning for data exfiltration attempts

---

---

# ADVANCED THREAT DETECTION PROJECTS

## Project 7: Brute Force Attack Detection

**Objective:** Identify users with excessive login attempts (potential hacker trying to guess passwords)

**Severity:** HIGH - Brute force is #1 way hackers gain access

**Search Query:**
```spl
index=_internal earliest=-7d
| stats count as login_attempts by user
| where login_attempts > 10
| sort - login_attempts
```

**What It Detects:**
- Users with 10+ login attempts = suspicious pattern
- Normal user: 1-3 failed logins (forgot password)
- Attacker: 100+ attempts/minute (automated brute force)

**Real-World Impact:**
- Detects compromised accounts early
- Prevents unauthorized access
- Reduces breach risk

**SOC Response Playbook:**

1. **Investigate:** Is this a real user?
2. **Check time:** When did attempts happen?
   - 9 AM (work hours) = lower risk
   - 2 AM (night) = suspicious
3. **Check IP:** Where did attempts come from?
   - Internal office IP = probably forgot password
   - External IP = probably attacker
4. **Decision:**
   - Legitimate: Reset password, notify user
   - Suspicious: Lock account immediately, escalate

**Results:**
- Found 2 users with elevated attempts
- Status: Normal (system users, not security threat)
- Next: Monitor daily for real attacks

**Screenshot:**
<img width="3795" height="578" alt="image" src="https://github.com/user-attachments/assets/488d1a02-274d-4c74-be77-90603160e769" />


---

## Dashboard Created
**Name:** Security Monitoring - Daily

**Purpose:** Real-time SOC monitoring dashboard with multiple panels showing:
- Log level distribution (severity tracking)
- System activity (host log volume)
- Alert status and trends

**Use in SOC:** This dashboard would be checked every morning by SOC analysts to identify overnight incidents and anomalies.

---

## Key Learnings

✓ How to construct effective SPL queries for security searches  
✓ Dashboard design best practices for SOC operations  
✓ Log parsing and field extraction techniques  
✓ Real-time threat detection and monitoring  
✓ Alert creation and incident triage  
✓ SIEM platform fundamentals (Splunk Cloud)  

---

## Technologies & Tools Used
- **Splunk Cloud** - SIEM platform for log aggregation and analysis
- **SPL (Splunk Processing Language)** - Query language for log analysis
- **Dashboard Creation** - Visualization of security metrics
- **Git & GitHub** - Version control and portfolio documentation

---

## Hands-On Experience
- ✓ Created 5+ saved searches for security monitoring
- ✓ Built real-time dashboards for threat detection
- ✓ Analyzed 700,000+ log events
- ✓ Designed SOC monitoring workflows
- ✓ Implemented log aggregation and visualization

---

## What's Next
- Advanced correlation searches for multi-event detection
- Alert rules and automated incident response
- Integration with security orchestration tools
- Incident response playbook automation
- Advanced threat hunting queries

---

## Portfolio Details
**Repository:** Splunk-SOC-Lab  
**Status:** Active learning & development  
**Last Updated:** May 2026

This lab demonstrates practical SOC analyst skills and readiness for entry-level security operations roles.
