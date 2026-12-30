## Overview

STRIX is an automated platform for Android dynamic malware analysis. It executes Android applications in isolated virtual devices, automatically interacts with them, and records their runtime behaviour.

The platform provides a centralized web interface for APK submission, behavioural analysis, risk assessment, and forensic reporting without requiring manual interaction with Android emulators.

STRIX is distributed as a packaged, closed-source Docker application.

**GitHub:** [vikrant-vikram/strix](https://github.com/vikrant-vikram/strix)

## Key Features

- Automated APK analysis.
- Android version-aware virtual device selection.
- Disposable, isolated analysis environments.
- Automated application exploration.
- LLM-assisted application exploration.
- Runtime API activity monitoring.
- Network endpoint identification.
- Permission and behavioural analysis.
- Screenshot timeline and GIF replay.
- Application crash monitoring.
- Risk scoring and sample prioritization.
- Indicators of Compromise (IOC) export.
- Centralized analysis dashboard.

## System Requirements

| Component | Requirement |
|-----------|-------------|
| Operating System | Linux |
| Virtualization | KVM with Intel VT-x or AMD-V |
| RAM | 8 GB or more |
| Storage | Approximately 30 GB |
| Container Runtime | Docker and Docker Compose |
| Network | Internet access during initial setup |
| Privileges | Root or sudo for initial host preparation |

## Installation

Download the deployment files and packaged STRIX image from the official repository and release page.

### 1. Prepare the host

Review the host preparation script before executing it on a dedicated analysis machine.

```bash
sudo bash host_prep.sh
```

This prepares the required virtualization, container, and Android device environment.

### 2. Load the Docker image

```bash
docker load -i strix_*.tar.gz
```

### 3. Start STRIX

```bash
docker compose up -d
```

### 4. Access the web interface

Open the following address from an authorized machine within your isolated analysis network:

```text
http://<host-ip>:8000/
```

## Analysis Workflow

| Stage | Description |
|-------|-------------|
| APK Submission | Upload an Android application through the web interface. |
| Environment Preparation | Prepare an isolated Android virtual device. |
| Application Exploration | Automatically interact with the application. |
| Runtime Monitoring | Record API activity, network endpoints, permissions, and other behavioural signals. |
| Risk Assessment | Generate a risk score based on observed behaviour. |
| Report Generation | Present the collected evidence through the analysis dashboard. |

## Analysis Modes

STRIX provides two application exploration modes.

### Automated Mode

Uses the built-in smart explorer to interact with the application without requiring additional LLM configuration.

### LLM Mode

Uses a language model to assist application exploration and interaction decisions.

## Understanding the Analysis Report

Once an analysis is complete, select **View Analysis** to inspect the results.

| Component | Description |
|-----------|-------------|
| Risk Score | Summarizes the observed behavioural risk. |
| Behavioural Signals | Highlights potentially suspicious runtime activities. |
| API Activity | Records observed application API interactions. |
| Network Endpoints | Displays observed network destinations. |
| Permissions | Presents application permission information. |
| Screenshots | Provides a visual timeline of application activity. |
| GIF Replay | Summarizes recorded visual interactions. |
| Crashes | Reports application failures during analysis. |
| IOC Export | Exports indicators for further investigation. |

A risk score should be treated as an investigative signal rather than definitive proof that an application is malicious.

## Managing STRIX

View application logs:

```bash
docker compose logs -f
```

Stop STRIX:

```bash
docker compose down
```

Restart STRIX:

```bash
docker compose up -d
```

## Data Persistence

The database and generated analysis artifacts are stored in:

```text
./strix-data/
```

This directory preserves analysis results across container restarts.

## Security Considerations

STRIX performs dynamic analysis by executing potentially malicious Android applications.

- Use a dedicated, isolated analysis machine.
- Keep the analysis environment separate from production networks.
- Restrict outbound network access.
- Limit access to the web interface to authorized users.
- Protect stored samples and analysis artifacts.
- Do not assume container isolation eliminates all security risks.

## Source and Distribution

STRIX is distributed as a packaged, closed-source Docker application. The public GitHub repository contains deployment instructions and supporting configuration files.

**Version:** 1.0.0

**Repository:** [github.com/vikrant-vikram/strix](https://github.com/vikrant-vikram/strix)

**Releases:** [STRIX Releases](https://github.com/vikrant-vikram/strix/releases)
