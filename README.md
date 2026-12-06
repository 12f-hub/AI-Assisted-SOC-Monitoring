# AI-Assisted SOC Monitoring and Security Analysis

An AI-assisted Security Operations Center (SOC) monitoring and alert analysis project integrating Wazuh, Python, Dify, Gemini, and Grafana.

## Project Overview

This project demonstrates an end-to-end security monitoring and AI-assisted alert analysis pipeline.

A Windows endpoint is monitored using Wazuh File Integrity Monitoring (FIM). When configured file activities are detected, Wazuh generates security alerts. A Python forwarder processes these alerts and sends them to a Dify workflow powered by Gemini for AI-assisted analysis.

The resulting structured analysis is stored in JSONL format, exposed through a Python API, and visualized using Grafana.

The goal is to provide SOC analysts with centralized visibility, risk assessment, supporting evidence, and recommended investigation actions.

## Objectives

- Monitor file creation, modification, and deletion activities on a Windows endpoint.
- Collect endpoint telemetry using Wazuh Agent.
- Detect configured security events using Wazuh Manager.
- Automate alert forwarding using Python.
- Analyze security alerts using Dify and Gemini.
- Generate structured AI analysis containing risk scores, severity, confidence, evidence, and recommended actions.
- Store AI analysis records in JSONL format.
- Expose stored analysis through a Python API.
- Visualize alerts and AI analysis using Grafana.
- Support SOC analyst investigation and decision-making.

## Architecture

```text
Windows Endpoint
      |
      v
Wazuh Agent
      |
      | TCP 1514
      v
Wazuh Manager
      |
      v
Wazuh Alert Generation
      |
      v
alerts.json
      |
      v
Python Forwarder
      |
      | HTTPS API
      v
Dify Workflow
      |
      v
Gemini AI Analysis
      |
      v
Structured JSON Response
      |
      v
JSONL Storage
      |
      v
Python API
      |
      | HTTP + API Key
      v
Grafana Dashboard
      |
      v
SOC Analyst Investigation
```

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Windows | Endpoint monitored for security activities |
| Wazuh Agent | Endpoint telemetry collection and FIM |
| Wazuh Manager | Central event processing and alert generation |
| Python | Alert forwarding and API implementation |
| Dify | AI workflow orchestration |
| Gemini | AI-assisted security alert analysis |
| JSONL | Structured analysis storage |
| Python API | Data access for visualization |
| Grafana | Security dashboard and visualization |
| Docker | Containerized NetAlertX lab component |
| VirtualBox | Virtual machine lab environment |

## Project Workflow

1. A file activity occurs on the Windows endpoint.
2. Wazuh Agent collects the configured event.
3. Wazuh Manager processes the event using decoders and detection rules.
4. Wazuh generates an alert when a configured rule matches.
5. The Python forwarder reads the generated alert.
6. The alert is submitted to the Dify workflow through an HTTPS API request.
7. Gemini analyzes the alert and returns structured output.
8. The Python forwarder stores the analysis in JSONL format.
9. The Python API serves the stored analysis.
10. Grafana retrieves and visualizes the data.
11. The SOC analyst reviews and validates the alert.

## AI Analysis Output

The AI workflow provides structured analysis including:

- Alert name
- Risk score
- Severity
- Confidence
- Summary
- Evidence
- Recommended actions

**Important:** AI-generated risk scores and recommendations are advisory. They do not independently confirm a security incident. The SOC analyst must validate the alert using supporting evidence before making a final decision.

## Security Considerations

- API keys and tokens must be stored securely.
- Secret environment files must never be committed to GitHub.
- Sensitive endpoint information must be sanitized before publication.
- AI-generated analysis must be reviewed and validated by a human analyst.
- Containment and remediation actions should follow approved security procedures.

## Project Scope

The current lab focuses on configured Windows File Integrity Monitoring events and downstream AI-assisted analysis.

Detection coverage depends on the Wazuh configuration and monitored data sources.

## Project Documentation

Detailed documentation, configuration explanations, testing evidence, and troubleshooting notes will be maintained in the `docs/` directory.

## Project Status

The end-to-end monitoring and AI analysis pipeline has been implemented and tested in a lab environment. Documentation, sanitized project artifacts, and demonstration materials are being prepared.

## Author

Cybersecurity Learning Project — AI-Assisted SOC Monitoring

