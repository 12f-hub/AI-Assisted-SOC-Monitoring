# Components and Tools

## 1. Project Overview

This project combines endpoint monitoring, SIEM alert generation, Python automation, AI-assisted security analysis, structured data storage, API integration, and dashboard visualization.

The tools work together to collect endpoint security events, analyze selected alerts, store the results, and present them for SOC analyst review.

## 2. Core Technologies

| Technology | Purpose | Role in This Project |
|---|---|---|
| Windows | Endpoint operating system | Generates endpoint activity monitored by the Wazuh Agent |
| Wazuh Agent | Endpoint monitoring | Monitors configured files and forwards collected events |
| Wazuh Manager | SIEM and alert management | Processes incoming events and generates security alerts |
| Python | Automation and integration | Reads Wazuh alerts, submits them for AI analysis, and provides API functionality |
| Dify | AI workflow orchestration | Manages the workflow used to process and analyze security alerts |
| Gemini AI | AI model | Analyzes alert information and generates structured findings |
| JSONL | Data storage format | Stores individual AI analysis records |
| Python API | Data access layer | Exposes stored analysis records through API endpoints |
| Grafana | Dashboard and visualization | Displays the AI analysis results for investigation |

## 3. Supporting Lab Infrastructure

| Technology | Purpose | Role in This Project |
|---|---|---|
| VirtualBox | Virtualization platform | Provides the virtual machine environment for the security lab |
| Ubuntu Server | Linux operating system | Hosts the Wazuh all-in-one deployment and Python services |
| Docker | Container platform | Runs the NetAlertX application |
| NetAlertX | Network monitoring and asset visibility | Provides additional network visibility within the lab environment |

> **Note:** NetAlertX is a supporting lab component. It is separate from the primary Wazuh-to-AI alert analysis pipeline.

## 4. Why These Technologies Are Used

### Wazuh

Wazuh provides endpoint monitoring and security event detection.

It is used to:

- Monitor configured files and directories.
- Detect file creation, modification, and deletion.
- Collect endpoint events through the Wazuh Agent.
- Process events through the Wazuh Manager.
- Generate alerts based on configured detection rules.

### Python

Python connects the different components of the project.

It is used for:

- Reading Wazuh alert records.
- Forwarding selected alerts to the Dify workflow.
- Processing AI-generated responses.
- Storing analysis results in JSONL format.
- Providing API endpoints to retrieve stored results.

### Dify

Dify orchestrates the AI analysis workflow.

It receives alert information from the Python Forwarder, passes the relevant information to the configured AI model, and returns structured analysis results.

### Gemini AI

Gemini analyzes the security alert information supplied through the Dify workflow.

The analysis includes:

- Alert name.
- Risk score.
- Severity.
- Confidence.
- Summary.
- Supporting evidence.
- Recommended actions.

AI findings are advisory and must be validated by a SOC analyst.

### JSONL

JSONL (JSON Lines) is used to store analysis results.

Each line contains an individual JSON record. This format allows the Python application to append and retrieve analysis records.

### Python API

The Python API makes the stored analysis available to Grafana.

The implemented endpoints include:

| Endpoint | Purpose |
|---|---|
| `/health` | Checks API availability |
| `/api/latest` | Retrieves the latest analysis |
| `/api/analyses?limit=100` | Retrieves analysis records |

The API listens on port `8010` and uses an `X-API-Key` header for access control.

### Grafana

Grafana provides the dashboard used to visualize the analysis results.

It retrieves data from the Python API and presents the stored security analysis in dashboard panels.

## 5. How the Technologies Work Together

The primary data flow is:

1. The Windows endpoint generates file activity.
2. The Wazuh Agent monitors the configured endpoint directory.
3. The Wazuh Agent sends events to the Wazuh Manager over TCP port `1514`.
4. The Wazuh Manager processes the events and generates alerts.
5. Alerts are written to `alerts.json`.
6. The Python Forwarder reads selected alerts.
7. The Python Forwarder submits alert information to the Dify workflow using HTTPS.
8. Dify orchestrates the analysis using Gemini AI.
9. The workflow returns structured JSON.
10. Python stores the analysis in JSONL format.
11. The Python API exposes the stored records.
12. Grafana retrieves and displays the analysis for SOC analyst review.

## 6. Security Considerations

The project uses several security practices:

- Communication with the Dify workflow uses HTTPS.
- The Python API requires an API key.
- API credentials and other secrets must be stored outside the public GitHub repository.
- Alert content is treated as untrusted input during AI analysis.
- AI-generated risk scores and recommendations are not considered confirmed incident findings.
- A SOC analyst must validate the evidence before deciding on a response.

## 7. Technology Responsibilities

The tools have distinct responsibilities:

| Layer | Technology | Responsibility |
|---|---|---|
| Endpoint | Windows | Generates endpoint activity |
| Collection | Wazuh Agent | Monitors endpoint events |
| Detection | Wazuh Manager | Processes events and generates alerts |
| Automation | Python Forwarder | Sends selected alerts for analysis |
| AI orchestration | Dify | Manages the analysis workflow |
| AI analysis | Gemini AI | Produces structured findings |
| Storage | JSONL | Stores analysis records |
| API | Python API | Provides access to stored results |
| Visualization | Grafana | Displays the analysis |
| Investigation | SOC Analyst | Reviews and validates findings |

## 8. Project Outcome

The integration of these technologies demonstrates an AI-assisted SOC monitoring workflow.

It connects endpoint monitoring, SIEM alert generation, Python automation, AI-based analysis, structured storage, API integration, and dashboard visualization into one investigation pipeline.

The objective is to improve security alert visibility and provide additional information to support SOC analyst investigations.
