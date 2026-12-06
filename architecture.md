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

