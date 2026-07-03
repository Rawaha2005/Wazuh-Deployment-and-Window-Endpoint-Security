Here is a condensed, impact-focused version of your GitHub documentation, optimized to fit within approximately 300 words while retaining all essential project details.

---

# Wazuh SIEM Deployment & Windows Endpoint Monitoring

## 📋 Project Overview

This repository documents the **Week 1 milestone of my SOC Analyst Internship at IT Simplera**. The project covers deploying **Wazuh SIEM**, onboarding a Windows endpoint, and configuring File Integrity Monitoring (FIM).

* **Prepared By:** Rawaha Sajid


* **Instructor:** Engr Zia Ullah


* **Institution:** IT Simplera


* **Date:** July 1, 2026



---

## 🎯 Objectives

* Deploy Ubuntu Server 22.04 LTS via Oracle VirtualBox.


* Install Wazuh All-in-One (Manager, Indexer, Dashboard).


* Configure a Bridged Network for endpoint-to-manager communication.


* Onboard a Windows endpoint using the Wazuh PowerShell agent.


* Configure File Integrity Monitoring (FIM) to generate real-time alerts.



---

## 💻 Lab Infrastructure

* **Hypervisor:** Oracle VirtualBox


* **SIEM Server:** Ubuntu Server 22.04 LTS (4 GB RAM, 2 CPU Cores)


* **Platform:** Wazuh All-in-One v4.14.5


* **Monitored Endpoint:** Windows 11 / Windows Server


* **Agent:** Wazuh Agent v4.14.5



---

## ⚙️ Core Implementation

### 1. SIEM Deployment & Networking

Configured the VM with a **Bridged Adapter** to ensure communication on the local subnet. Deployed the Wazuh stack using the automated assistant:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a

```

### 2. Agent Enrollment

Generated the deployment command via the Wazuh Dashboard and executed it in an administrative PowerShell terminal on the Windows host:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.5-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.18.66' WAZUH_AGENT_NAME='Windows11'
NET START Wazuh

```

### 3. File Integrity Monitoring (FIM)

Modified the agent's `ossec.conf` file to monitor the user Desktop in real time:

```xml
<directories check_all="yes" report_changes="yes" realtime="yes">C:\Users\DELL\Desktop</directories>

```

Restarted the agent service to successfully synchronize and visualize file modification alerts on the dashboard.

---

## 🛠️ Troubleshooting Matrix

* **Insufficient Memory:** Fixed installation failures by increasing VM RAM from 3 GB to 4 GB.


* **Network Isolation:** Switched from NAT to Bridged Mode to allow direct host-to-manager connection.


* **Dashboard API Offline:** Resolved localized synchronization errors by restarting the Wazuh services.
