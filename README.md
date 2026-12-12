# AI-Based Threat Detection System

An intelligent cybersecurity monitoring project that uses machine learning and rule-based analysis to identify suspicious web traffic and potential security threats.

This project explores how AI-driven anomaly detection can support web application security by analysing server logs, identifying unusual activity and presenting security alerts through a monitoring dashboard.

## Project Overview

The system analyses Nginx web-server access logs and evaluates incoming requests using a combination of machine learning models and predefined security rules.

Its main objectives are:

- Identify suspicious web requests and potential attack patterns.
- Analyse traffic using machine learning and rule-based techniques.
- Assign risk scores and severity levels to detected events.
- Present security events through a real-time monitoring dashboard.
- Support testing through simulated attack traffic.

## Key Features

- **Machine Learning Detection:** Uses an ensemble of Autoencoder, Random Forest and Isolation Forest models.
- **Rule-Based Analysis:** Identifies patterns associated with SQL injection, XSS, path traversal, command injection, Log4Shell and SSRF.
- **Log Processing:** Parses server logs and extracts 35-dimensional feature vectors for analysis.
- **Threat Classification:** Evaluates events and assigns risk scores and severity levels.
- **Real-Time Monitoring:** Uses WebSockets to deliver security alerts to the dashboard.
- **Model Training:** Supports initial model training with synthetic data and subsequent retraining using stored events.
- **Attack Simulation:** Includes a development tool for generating different types of web traffic for testing.

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, TypeScript, Vite |
| Machine Learning | PyTorch, Scikit-learn, ONNX Runtime |
| Database | PostgreSQL |
| Caching and Messaging | Redis |
| Deployment | Docker Compose |

## System Architecture

The application follows a four-stage processing pipeline:

1. **Log Parsing:** Reads and processes raw Nginx access logs.
2. **Feature Extraction:** Converts requests into structured feature vectors.
3. **Threat Detection:** Applies security rules and machine learning models to identify suspicious activity.
4. **Alert Processing:** Stores detected events and distributes alerts through the backend.

## Machine Learning Approach

The detection system combines three models:

- Autoencoder – helps identify unusual patterns through reconstruction error.
- Random Forest – supports classification of known traffic patterns.
- Isolation Forest – identifies anomalous observations.

The ensemble combines model outputs to evaluate suspicious activity. The system also uses predefined security rules to identify known attack patterns.

## Threat Categories

The project includes detection patterns for:

- SQL Injection
- Cross-Site Scripting (XSS)
- Path Traversal
- Command Injection
- Log4Shell
- Server-Side Request Forgery (SSRF)
- Automated scanning activity
- Unusual traffic patterns

## Risk Classification

Detected events are assigned a risk score between 0.0 and 1.0.

| Severity | Risk Score |
|---|---|
| High | 0.70 and above |
| Medium | 0.50–0.69 |
| Low | Below 0.50 |

Higher-risk events can be stored and sent as real-time alerts for further investigation.

## Running the Project

### Prerequisites

- Docker Desktop
- Git
- Python (for the attack simulation utility, if running it outside Docker)

### Setup

Clone this repository:

```bash
git clone https://github.com/Maanisha27/AI-Threat-Detection.git
cd AI-Threat-Detection
```

Configure the environment:

```bash
cp .env.example .env
```

Start the application:

```bash
docker compose -f dev.compose.yml up -d
```

Once the services are running, access the dashboard at:

```text
http://localhost:46969
```

The initial startup may take a few minutes while the services and machine learning models are initialized.

## Attack Simulation

The project includes a development log simulator for testing different traffic scenarios.

```bash
docker compose -f dev-log/compose.yml up -d
python dev-log/simulate.py mixed -n 100
```

Available simulation modes include:

`normal`, `sqli`, `xss`, `traversal`, `cmdi`, `log4shell`, `ssrf`, `scanner`, `flood`, and `mixed`.

## API Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /health` | Service health check |
| `GET /stats` | Threat statistics |
| `GET /threats` | Retrieve threat events |
| `GET /models/status` | View model status |
| `POST /models/retrain` | Trigger model retraining |
| `POST /ingest/batch` | Submit log entries |
| `WS /ws/alerts` | Receive real-time alerts |

Most API endpoints require an `X-API-Key` header.

## Learning and Development Objectives

As part of my cybersecurity learning and project evaluation, I am exploring:

- Machine learning applications in cybersecurity.
- Network and web application threat detection.
- Security log analysis and anomaly detection.
- AI-assisted monitoring and alert generation.
- Testing and evaluating detection accuracy.
- Understanding the integration of frontend, backend and ML components.

Further development and testing will focus on understanding the implementation, evaluating detection results and exploring possible improvements.

## Original Project and Attribution

This repository is based on the open-source **AI Threat Detection** project available in the following repository:

https://github.com/CarterPerez-dev/Cybersecurity-Projects

The original implementation and its contributors are credited for the underlying project. This repository is maintained as a separate learning and development copy for cybersecurity education and experimentation.

The original AGPL-3.0 license is retained. Please refer to the `LICENSE` file for licensing terms.

---

**Project Domain:** Artificial Intelligence + Cybersecurity  
**Focus Areas:** Threat Detection, Machine Learning, Web Security and Security Monitoring
