# DeployX V1 — System Design & Modeling

![Version](https://img.shields.io/badge/Version-1.0-blue)
![Project](https://img.shields.io/badge/Project-Software%20Engineering-2563EB)
![Cloud](https://img.shields.io/badge/Cloud-AWS-FF9900)
![Diagrams](https://img.shields.io/badge/Diagrams-Draw.io-F08705)
![University](https://img.shields.io/badge/University-Innovation%20University-6366F1)

## Project Overview

**DeployX** is a cloud deployment and operations platform designed to simplify the deployment and management of applications from GitHub repositories to Amazon Web Services (AWS).

The platform provides a guided workflow covering source analysis, deployment readiness, infrastructure provisioning, application deployment, database management, monitoring, and cost governance.

## Repository Purpose

This repository contains the system modeling and design diagrams of DeployX V1, prepared as part of the Software Engineering course project at Innovation University.

The diagrams represent the system's intended architecture, functional behavior, data flows, structural relationships, and interactions with external services, based on the Software Requirements Specification (SRS).

## System Diagrams

| No. | Diagram | Description | Access |
|---|---|---|---|
| 01 | Context Diagram | System boundaries and external entities. | [View](./DeployX_Context_Diagram_V2.drawio) |
| 02 | Data Flow Diagrams | Data movement and internal system processes. | [View](./DeployX_Simplified_DFD_V2.drawio) |
| 03 | Use Case Diagrams | System functionality and actor interactions. | [View](./UseCase/) |
| 04 | Class Diagram | System classes, attributes, and relationships. | [View](./04-Class-Diagram.drawio) |
| 05 | Sequence Diagrams | Time-ordered interactions between system components. | [View](./DeployX_Sequence_Diagrams/) |
| 06 | Communication Diagrams | Object interactions and message exchanges. | [View](./DeployX_Communication_Diagrams/) |

## Repository Structure

```text
DeployX_Diagrams/
│
├── DeployX_Context_Diagram_V2.drawio
├── DeployX_Simplified_DFD_V2.drawio
├── 04-Class-Diagram.drawio
│
├── UseCase/
│   ├── 01_UseCase_Identity_GitHub.drawio
│   ├── 02_UseCase_Projects_Workloads.drawio
│   ├── 03_UseCase_Deployment_Databases.drawio
│   └── 04_UseCase_Cost_Lifecycle_Admin.drawio
│
├── DeployX_Sequence_Diagrams/
│   ├── DeployX_Sequence_P1.drawio
│   ├── DeployX_Sequence_P2.drawio
│   └── DeployX_Sequence_P3.drawio
│
├── DeployX_Communication_Diagrams/
│   ├── DeployX_Communication_P1.drawio
│   ├── DeployX_Communication_P2.drawio
│   └── DeployX_Communication_P3.drawio
│
└── README.md
```

## Data Flow Diagram Levels

The Data Flow Diagram file contains four modeling views:

| Level | Description |
|---|---|
| Level 0 | High-level representation of the entire system. |
| Level 1 | Decomposition into major functional processes and logical data stores. |
| Level 2 — Deployment | Detailed application deployment data flows. |
| Level 2 — Finance | Detailed cost, budget, prepaid balance, and financial admission data flows. |

## Core System Features

- Authentication and authorization.
- GitHub repository integration.
- Project and workload management.
- Static analysis and deployment readiness.
- Automated application build and deployment.
- AWS infrastructure provisioning.
- Managed databases, backups, and recovery.
- Monitoring, logging, and diagnostics.
- Cost and prepaid balance management.
- Resource lifecycle management.
- Notifications and audit records.

## How to View the Diagrams

All diagrams are provided in editable `.drawio` format.

1. Open [Draw.io](https://app.diagrams.net/).
2. Download the required diagram from this repository.
3. Select **File → Open From → Device**.
4. Select the downloaded `.drawio` file.
5. View, edit, or export the diagram as needed.

## Clone the Repository

```bash
git clone https://github.com/deployxv1-IU/DeployX_Diagrams.git
cd DeployX_Diagrams
```

## Design Principles

- Simplicity and readability.
- Requirements traceability.
- Separation of responsibilities.
- Consistent system modeling.
- Security and access control.
- Maintainability and extensibility.

## Academic Information

| Information | Details |
|---|---|
| Project Name | DeployX V1 |
| University | Innovation University |
| Faculty | Computers and Information Technology |
| Course | Software Engineering |
| Category | System Analysis, Design & Modeling |
| Academic Year | 2026–2027 |
| Modeling Tool | Draw.io |

---

<div align="center">

**DeployX V1**

*From GitHub to Cloud. Without the Complexity.*

Developed by the DeployX Team — Innovation University

</div>
