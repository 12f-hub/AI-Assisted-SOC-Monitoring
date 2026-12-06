# Wazuh Configuration and File Integrity Monitoring (FIM)

## 1. Overview

This project uses Wazuh File Integrity Monitoring (FIM) to monitor file activity on a Windows endpoint.

FIM helps identify changes to monitored files and directories, including:

- File creation.
- File modification.
- File deletion.

The Wazuh Agent monitors the configured Windows directory and forwards collected security events to the Wazuh Manager for processing.

## 2. Wazuh Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh |
| Wazuh Version | 4.14.10 |
| Endpoint Operating System | Windows |
| Endpoint Component | Wazuh Agent |
| Server Component | Wazuh Manager |
| Agent Status | Active |
| Agent ID | 001 |
| Agent-to-Manager Communication | TCP 1514 |
| Wazuh Alert File | `/var/ossec/logs/alerts/alerts.json` |

## 3. FIM Monitoring Configuration

The Windows endpoint uses a dedicated test directory for File Integrity Monitoring.

**Monitored directory:**

`C:\Users\Sevitha\OneDrive\Desktop\Wazuh-FIM-Test`

This directory is used to generate file activity and observe the corresponding Wazuh security alerts.

The monitoring workflow identifies changes within the configured directory and sends the resulting events to the Wazuh Manager.

## 4. FIM Detection Events

The project tested three primary file integrity activities.

| Activity | Wazuh Rule ID | Description |
|---|---:|---|
| File Added | 554 | Detects a newly created file |
| File Modified | 550 | Detects changes to an existing file |
| File Deleted | 553 | Detects deletion of a monitored file |

These alerts provide visibility into changes occurring within the monitored Windows directory.

## 5. FIM Testing Procedure

### Test 1: File Creation

**Objective:** Verify that Wazuh detects a newly created file.

Procedure:

1. Open the configured FIM test directory.
2. Create a new text file.
3. Allow the Wazuh Agent to collect the event.
4. Check the Wazuh Manager alert records.
5. Identify the corresponding file-added alert.

Expected detection:

- Activity: File Added
- Rule ID: 554

### Test 2: File Modification

**Objective:** Verify that Wazuh detects changes to an existing file.

Procedure:

1. Open an existing file in the FIM test directory.
2. Add or modify its contents.
3. Save the file.
4. Allow the Wazuh Agent to collect the event.
5. Check the Wazuh Manager alert records.

Expected detection:

- Activity: File Modified
- Rule ID: 550

### Test 3: File Deletion

**Objective:** Verify that Wazuh detects the deletion of a monitored file.

Procedure:

1. Select an existing test file.
2. Delete the file.
3. Allow the Wazuh Agent to collect the event.
4. Check the Wazuh Manager alert records.

Expected detection:

- Activity: File Deleted
- Rule ID: 553

## 6. Wazuh Alert Generation and Storage

The Wazuh Agent forwards collected events to the Wazuh Manager over TCP port `1514`.

The Wazuh Manager processes the incoming events and evaluates them against configured detection rules.

Generated alerts are stored in:

`/var/ossec/logs/alerts/alerts.json`

The Python Forwarder reads selected alert records from this file and submits them to the AI analysis workflow.

## 7. FIM Alert Processing Flow

```text
Windows Endpoint
       |
       v
FIM Test Directory
       |
       v
Wazuh Agent
       |
       | TCP 1514
       v
Wazuh Manager
       |
       v
FIM Rule Evaluation
       |
       v
Generated Security Alert
       |
       v
alerts.json
       |
       v
Python Forwarder
       |
       v
Dify AI Analysis Workflow
```

## 8. Security Relevance

File Integrity Monitoring helps SOC analysts identify unexpected changes to monitored files.

Potential investigation scenarios include:

- Unexpected file creation.
- Unauthorized file modification.
- Suspicious file deletion.
- Changes to sensitive directories.
- Unexpected changes that may require further investigation.

A FIM alert does not automatically indicate malicious activity. The analyst must examine the event context, affected file, user activity, and supporting evidence before deciding whether escalation is required.

## 9. Project Outcome

The FIM implementation demonstrates how endpoint file activity can be monitored using Wazuh and converted into security alerts.

The generated alerts become an input to the Python-based forwarding process and the AI-assisted SOC analysis pipeline.

This integration provides an additional layer of visibility into endpoint security events and supports investigation by SOC analysts.

## 10. Configuration Evidence

The following evidence can be added to document the implementation:

- [ ] Screenshot of the Windows FIM test directory.
- [ ] Screenshot showing the Wazuh Agent active.
- [ ] Screenshot of a file-added alert (Rule ID 554).
- [ ] Screenshot of a file-modified alert (Rule ID 550).
- [ ] Screenshot of a file-deleted alert (Rule ID 553).
- [ ] Screenshot of the corresponding alerts in Wazuh.
