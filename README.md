# Telemetry-provisioning-as-code-with-a-measured-ATT-CK-coverage-matrix.
A reproducible, code-driven Blue Team telemetry lab. Use Ansible to configure Linux auditd, explore security events in Elasticsearch and Kibana, and measure telemetry coverage across 20 MITRE ATT&amp;CK techniques. Includes a coverage matrix, evidence pack, and gap report—all designed to run locally with one Linux VM and Docker.
# Telemetry-first Defence Lab as Code

**Project 01/24 · January 2027 · Blue Team Portfolio Programme**

A reproducible, code-driven security telemetry lab designed to assess monitoring visibility across selected MITRE ATT&CK techniques.

## 1. Project Overview

This project investigates a fundamental Blue Team question:

**If suspicious activity occurs on a Linux system, can we collect the relevant security telemetry, forward it to a searchable platform, and investigate the resulting evidence?**

The lab uses Ansible to automate Linux audit configuration, auditd to generate system audit records, Filebeat to transport logs, and Elasticsearch and Kibana to store and investigate security events.

## 2. Objectives

- Automate Linux security telemetry configuration using Ansible.
- Configure and validate auditd monitoring rules.
- Collect and forward audit logs using Filebeat.
- Deploy Elasticsearch and Kibana locally using Docker.
- Assess telemetry visibility across 20 selected MITRE ATT&CK techniques.
- Document monitoring gaps and improvement recommendations.
- Publish reproducible configurations and validation evidence.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Monitored target system |
| Ansible | Configuration automation |
| auditd | Linux system auditing |
| Docker | Local application deployment |
| Filebeat | Log collection and forwarding |
| Elasticsearch | Event storage, indexing and search |
| Kibana | Investigation and visualisation |
| Sysmon | Optional Windows telemetry extension |

## 4. Architecture

The required Linux telemetry pipeline is:

```text
Linux Activity
      |
      v
    auditd
      |
      v
  Audit Logs
      |
      v
   Filebeat
      |
      v
Elasticsearch
      |
      v
    Kibana
```

Ansible automates the Linux audit configuration.

An optional Windows environment may use Sysmon and Filebeat to forward Windows telemetry.

## 5. Planned Deliverables

- Ansible configuration playbook.
- Linux auditd monitoring rules.
- Local Elastic Stack deployment.
- Telemetry validation tests.
- MITRE ATT&CK coverage matrix covering 20 selected techniques.
- Evidence package.
- Security telemetry gap report.
- Technical documentation and demonstration.

## 6. Coverage Assessment Methodology

Each selected technique will be assessed using evidence-based classifications:

| Status | Meaning |
|---|---|
| Verified | Relevant telemetry was generated, collected and investigated successfully. |
| Partial | Some relevant telemetry was available, but visibility was incomplete. |
| Not tested | No validation evidence has been produced. |
| Not applicable | The technique is outside the defined test scope. |

**Important:** Telemetry coverage does not automatically imply detection coverage. This project focuses primarily on demonstrating and measuring visibility, not claiming that every technique generates a working detection alert.

## 7. Project Status

**Current status: Repository initialised — implementation not yet started.**

| Milestone | Status |
|---|---|
| Public GitHub repository | Complete |
| Project documentation | In progress |
| Linux environment | Not started |
| Ansible automation | Not started |
| auditd configuration | Not started |
| Elastic Stack deployment | Not started |
| Telemetry validation | Not started |
| ATT&CK coverage assessment | Not started |
| Gap analysis | Not started |
| Final publication | Not started |

Statuses will be updated only when work is completed and supported by evidence.

## 8. Scope and Limitations

The required implementation uses one Linux target and a locally deployed Docker-based Elastic Stack.

Windows telemetry through Sysmon is optional. Any untested Windows coverage will be explicitly documented as untested.

The lab is intended for controlled, authorised security testing in an isolated environment.

## 9. Repository Structure

Project configurations, automation, test procedures, evidence, coverage assessments and reports will be organised into separate directories as implementation progresses.

## 10. Author MANPREET SINGH


Blue Team | Security Monitoring | Detection Engineering | Security Automation
