# SOC Mini Threat Hunt

## Overview

This project simulates a multi-stage endpoint compromise and demonstrates the detection, investigation, and analysis of attacker activity using Sysmon and Splunk Enterprise.

The objective was to generate realistic attack telemetry, collect forensic evidence, build detections, and reconstruct the attack timeline through threat hunting techniques.

## Lab Environment

### SIEM

- Splunk Enterprise

### Endpoint

- Windows 11
- Sysmon Installed

### Supporting Infrastructure

- Ubuntu Linux
- Splunk Universal Forwarder
- VirtualBox

## Attack Chain Simulated

### Stage 1 - Execution

Suspicious PowerShell activity generated using commonly abused command-line arguments:

- `-nop`
- `-w hidden`

### Stage 2 - Account Creation

A new local account was created:

```text
analyst1
```

### Stage 3 - Privilege Escalation

The new account was added to the local Administrators group.

### Stage 4 - Persistence

A scheduled task named:

```text
LabTask
```

was created through:

```text
schtasks.exe
```

and identified through Sysmon process creation logging.

## Evidence Collected

- PowerShell execution telemetry
- User account creation events
- Administrator group modification events
- Scheduled task creation activity
- Splunk correlation searches
- Threat timeline reconstruction

## MITRE ATT&CK Mapping

| Technique | Description |
|------------|-------------|
| T1059.001 | PowerShell |
| T1136 | Create Account |
| T1098 | Account Manipulation |
| T1053 | Scheduled Task / Job |

## Investigation Outcome

The collected evidence showed a complete attack chain consisting of execution, account creation, privilege escalation, and persistence.

Multiple detection opportunities were identified throughout the attack lifecycle.

## Escalation Decision

Escalated

### Reason

The combination of PowerShell execution, unauthorized account creation, administrator privilege assignment, and persistence establishment represents activity commonly associated with endpoint compromise.

## Skills Demonstrated

- Threat Hunting
- Detection Engineering
- Splunk SPL
- Sysmon Analysis
- Windows Event Log Analysis
- Timeline Reconstruction
- Incident Response
- MITRE ATT&CK Mapping
