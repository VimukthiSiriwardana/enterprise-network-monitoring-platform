<div align="center">

# 📊 Enterprise Network Monitoring Platform

### Infrastructure Monitoring and Observability Project

![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Oracle_VirtualBox-blue?style=for-the-badge\&logo=virtualbox)
![OS](https://img.shields.io/badge/OS-Ubuntu-orange?style=for-the-badge\&logo=ubuntu)
![Monitoring](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?style=for-the-badge\&logo=prometheus)
![Visualization](https://img.shields.io/badge/Visualization-Grafana-F46800?style=for-the-badge\&logo=grafana)

<br/>

> *Design, deployment, configuration, and validation of an enterprise-grade monitoring infrastructure using Prometheus, Grafana, Alertmanager, Blackbox Exporter, SNMP, and Telegram notifications.*

</div>

---

# 📋 Table of Contents

* [Overview](#-overview)
* [Project Highlights](#-project-highlights)
* [Infrastructure Architecture](#-infrastructure-architecture)
* [Monitoring Architecture](#-monitoring-architecture)
* [Implemented Components](#-implemented-components)
* [Validation and Testing](#-validation-and-testing)
* [Project Gallery](#-project-gallery)
* [Technical Skills Demonstrated](#-technical-skills-demonstrated)
* [Key Learning Outcomes](#-key-learning-outcomes)
* [Documentation](#-documentation)
* [Author](#-author)

---

# 🔍 Overview

This project demonstrates the deployment of a centralized enterprise monitoring platform capable of collecting, storing, visualizing, and alerting on infrastructure metrics from multiple Linux hosts.

The monitoring environment was implemented using Oracle VirtualBox and consists of a dedicated monitoring server together with multiple monitored Ubuntu client systems.

The platform integrates several industry-standard observability tools including:

* Prometheus
* Grafana
* Node Exporter
* Alertmanager
* Blackbox Exporter
* SNMP
* Telegram Notifications

The objective was to gain practical experience in Linux administration, infrastructure monitoring, observability, alert engineering, network monitoring, and troubleshooting.

---

# 🚀 Project Highlights

* Multi-host infrastructure monitoring
* Real-time system metrics collection
* Grafana dashboard visualization
* Alertmanager integration
* Telegram alert notifications
* Blackbox Exporter availability monitoring
* ICMP reachability testing
* SNMP-based monitoring
* Fault detection and alert validation
* Linux system administration

---

# 🏗️ Infrastructure Architecture

## Environment Configuration

| Component               | Configuration     |
| ----------------------- | ----------------- |
| Virtualization Platform | Oracle VirtualBox |
| Monitoring Server       | Ubuntu 22.04 LTS  |
| Client01                | Ubuntu 22.04 LTS  |
| Client02                | Ubuntu 22.04 LTS  |
| Internal Network        | 192.168.6.0/24    |

## Network Inventory

| System            | IP Address   | Role                |
| ----------------- | ------------ | ------------------- |
| Monitoring Server | 192.168.6.10 | Monitoring Platform |
| Client01          | 192.168.6.11 | Monitored Host      |
| Client02          | 192.168.6.12 | Monitored Host      |

## Network Topology

![Network Topology](architecture/network-topology.png)

---

# 🔗 Monitoring Architecture

```text
Client01 / Client02
        │
        ▼
   Node Exporter
        │
        ▼
    Prometheus
        │
 ┌──────┴──────┐
 ▼             ▼
Grafana   Alertmanager
                │
                ▼
         Telegram Bot

Additional Monitoring:

Blackbox Exporter ──► ICMP Reachability Monitoring

SNMP ──► Network Device Monitoring
```

---

# ⚙️ Implemented Components

## 📈 Prometheus

Configured Prometheus as the central metrics collection and storage platform.

### Capabilities

* Metrics scraping
* Time-series data storage
* Alert rule evaluation
* Target monitoring

---

## 📊 Grafana

Implemented Grafana for visualization and dashboard management.

### Capabilities

* Dashboard visualization
* Real-time monitoring
* Historical metrics analysis
* Resource utilization tracking

---

## 🖥️ Node Exporter

Installed Node Exporter on monitored Linux hosts.

### Capabilities

* CPU monitoring
* Memory monitoring
* Disk monitoring
* Filesystem monitoring
* Network interface monitoring

---

## 🚨 Alertmanager

Configured Alertmanager for centralized alert handling.

### Capabilities

* Alert grouping
* Alert routing
* Notification management
* Incident handling

---

## 📡 Blackbox Exporter

Implemented Blackbox Exporter for availability monitoring.

### Capabilities

* ICMP monitoring
* Service reachability testing
* Availability verification

---

## 🌐 SNMP Monitoring

Configured SNMP services for additional monitoring capabilities.

### Capabilities

* System information retrieval
* Interface monitoring
* Remote device monitoring

---

## 📱 Telegram Integration

Implemented Telegram notifications for real-time alert delivery.

### Capabilities

* Alert notifications
* Incident awareness
* Remote monitoring updates

---

# ✅ Validation and Testing

| Validation Activity              | Result   |
| -------------------------------- | -------- |
| VM Deployment Verification       | ✅ Passed |
| Internal Network Connectivity    | ✅ Passed |
| SSH Connectivity Testing         | ✅ Passed |
| Node Exporter Verification       | ✅ Passed |
| Prometheus Target Monitoring     | ✅ Passed |
| Grafana Dashboard Validation     | ✅ Passed |
| Alertmanager Integration Testing | ✅ Passed |
| Telegram Notification Testing    | ✅ Passed |
| Blackbox Monitoring Validation   | ✅ Passed |
| SNMP Service Verification        | ✅ Passed |
| Node Failure Detection Testing   | ✅ Passed |

---

# 🖼️ Project Gallery

<details>
<summary><strong>📊 Grafana Dashboards</strong></summary>

<br/>

![Grafana Dashboard Client01](screenshots/01-grafana-dashboard-client01.png)

![Grafana Dashboard Client02](screenshots/02-grafana-dashboard-client02.png)

</details>

<details>
<summary><strong>📈 Prometheus Monitoring</strong></summary>

<br/>

![Prometheus Targets](screenshots/03-prometheus-targets.png)

</details>

<details>
<summary><strong>📡 Blackbox Monitoring</strong></summary>

<br/>

![Blackbox Monitoring](screenshots/04-blackbox-monitoring.png)

</details>

<details>
<summary><strong>🚨 Alerting System</strong></summary>

<br/>

![NodeDown Alert](screenshots/05-nodedown-alert.png)

</details>

<details>
<summary><strong>📱 Telegram Notifications</strong></summary>

<br/>

![Telegram Alert](screenshots/06-telegram-alert.png)

</details>

---

# 🛠️ Technical Skills Demonstrated

| Category             | Skills                               |
| -------------------- | ------------------------------------ |
| Linux Administration | Ubuntu Server, SSH, Netplan          |
| Monitoring           | Prometheus, Grafana, Node Exporter   |
| Alerting             | Alertmanager, Telegram Integration   |
| Network Monitoring   | SNMP, Blackbox Exporter              |
| Observability        | Metrics Collection, Visualization    |
| Virtualization       | Oracle VirtualBox                    |
| Networking           | IP Addressing, Internal Networks     |
| Troubleshooting      | Service Validation, Incident Testing |

---

# 📚 Key Learning Outcomes

Through this project, practical experience was gained in:

* Infrastructure monitoring deployment
* Enterprise observability concepts
* Linux system administration
* Metrics collection and visualization
* Alert engineering
* Availability monitoring
* Network monitoring techniques
* Infrastructure troubleshooting
* Technical documentation

---

# 📄 Documentation

📘 **Technical Project Report**

👉 [View Full Project Report](docs/Enterprise_Network_Monitoring_Platform_Vimukthi_Siriwardana.pdf)

---

# 👤 Author

## Vimukthi Siriwardana

**BSc (Hons) in Information Technology Undergraduate**
**Specializing in Computer Systems & Network Engineering (CSNE)**

Sri Lanka Institute of Information Technology (SLIIT)

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge\&logo=linkedin)](https://www.linkedin.com/in/vimukthisiriwardana)

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge\&logo=github)](https://github.com/VimukthiSiriwardana)

---

<div align="center">

⭐ Thank you for visiting this project repository.

</div>
