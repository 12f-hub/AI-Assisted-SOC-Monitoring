# System Architecture

## 1. Project Overview

This project implements an AI-assisted Security Operations Center (SOC) monitoring pipeline using Wazuh, Python, Dify, Gemini AI, JSONL storage, a Python API, and Grafana.

The system monitors security events on a Windows endpoint, collects alerts through Wazuh, sends selected alerts for AI-assisted analysis, stores the analysis results, and displays them through a Grafana dashboard.

The AI-generated analysis supports investigation. It does not replace the SOC analyst's judgment.

## 2. Architecture Diagram

```text
+---------------------------+
|     Windows Endpoint      |
|                           |
|  File Integrity Monitoring|
+-------------+-------------+
              |
              v
+---------------------------+
|       Wazuh Agent         |
|  Monitors endpoint events |
+-------------+-------------+
              |
              | TCP 1514
              v
+---------------------------+
|      Wazuh Manager        |
|  Receives and processes   |
|       security events     |
+-------------+-------------+
              |
              v
+---------------------------+
|         alerts.json       |
|   Generated Wazuh alerts  |
+-------------+-------------+
              |
              v
+---------------------------+
|     Python Forwarder      |
| Reads and filters alerts  |
+-------------+-------------+
              |
              | HTTPS API request
              v
+---------------------------+
|       Dify Workflow       |
|  AI analysis workflow     |
+-------------+-------------+
              |
              v
+---------------------------+
|        Gemini AI          |
| Analyzes alert information|
+-------------+-------------+
              |
## 3. Architecture Components

Component

Responsibility

Windows Endpoint

Generates endpoint activity, such as file creation, modification, and deletion

Wazuh Agent

Monitors the endpoint and sends collected events to the Wazuh Manager

Wazuh Manager

Receives events, evaluates configured rules, and generates security alerts

alerts.json

Stores generated Wazuh alert records

Python Forwarder

Reads alert records and submits selected events to the Dify workflow

Dify Workflow

Orchestrates the AI analysis process

Gemini AI

Analyzes the supplied alert information and generates structured findings

JSONL Storage

Stores individual AI analysis results as JSON Lines records

Python API

Exposes stored analysis data through API endpoints

Grafana

Retrieves and visualizes analysis data

SOC Analyst

Reviews evidence, validates findings, and makes the final decision

4. End-to-End Workflow

The Windows endpoint generates file activity.

The Wazuh Agent monitors the configured files and directories.

The agent forwards collected events to the Wazuh Manager over TCP port 1514.

The Wazuh Manager processes events and generates alerts based on configured rules.

Generated alerts are recorded in alerts.json.

The Python Forwarder reads and selects alert records for analysis.

The forwarder submits the alert information to the Dify workflow using an HTTPS API request.

The Dify workflow uses Gemini AI to analyze the alert.

The workflow returns structured JSON containing the analysis.

The Python application stores the analysis in JSONL format.

The Python API exposes stored records to Grafana.

Grafana displays the analysis for SOC analyst review.

5. AI Analysis Output

The AI workflow returns structured information containing:

Field

Description

alert_name

Name of the security alert

risk_score

Numerical risk score from 0 to 100

severity

Assessed severity level

confidence

Confidence level of the analysis

summary

Short explanation of the alert

evidence

Supporting information from the supplied alert

recommended_actions

Suggested investigation or response actions

The AI output is advisory. A high risk score or severity rating does not independently prove malicious activity.

6. Python API

The Python API provides access to stored analysis records.

Endpoint

Purpose

/health

Checks API availability

/api/latest

Retrieves the latest analysis

/api/analyses?limit=100

Retrieves analysis records with a configurable limit

The API uses an X-API-Key header for access control.

7. Data Flow and Trust Boundaries

Wazuh is responsible for endpoint monitoring and security alert generation.

The Python Forwarder connects Wazuh alert data to the AI workflow.

The alert content is treated as untrusted input by the AI workflow.

The AI analysis is not treated as a confirmed security incident.

API access is protected using an API key.

The SOC analyst validates evidence before taking response actions.

8. Project Scope

The project demonstrates an integrated monitoring and analysis workflow combining endpoint monitoring, SIEM alert generation, Python automation, AI-assisted analysis, structured storage, API integration, and dashboard visualization.

The purpose is to support SOC investigation and improve visibility into endpoint security events
