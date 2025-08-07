# Bash-Scripts

**Repository Type:** Work-in-Progress  
**Primary Language:** Bash  
**Directory Purpose:** Centralized location for standalone, utility-based Bash scripts intended for use in Linux/Unix environments.

---

## Overview

This repository serves as an ongoing collection of lightweight Bash scripts. It is intended for internal referencing and tooling development related to system administration, network configuration, log handling, monitoring, and general task automation.

All scripts in this directory are modular, CLI-executable, and generally scoped to perform a specific function or task. Where appropriate, scripts are documented and include inline comments, usage examples, and supporting Markdown files.

---

## Repository Structure

```plaintext 
bash-scripts/
├── README.md
├── LICENSE
├── quick-tools/
│   ├── script-name/
│   └── notes/
│       └── usage-notes.md
└── docs/
    └── script-types.md
```

---

## Script Categories

Below is a reference of commonly used Bash script types that may be included here over time:

### 1. **Setup / Installation Scripts**
Scripts intended to automate the installation of software or the setup of environments.

> Example: `nginx-install-script.sh`

---

### 2. **Task Automation Scripts**
Scripts designed for automating system-level tasks such as backups, cleanups, or routine checks. Suitable for scheduling via cron.

> Example: `backup-config.sh`, `rotate-logs.sh`

---

### 3. **Monitoring / Health Check Scripts**
Scripts that query system health, network status, or service availability.

> Example: `vm-health-check.sh`, `ping-sweep.sh`

---

### 4. **Security / Audit Scripts**
Scripts that perform system audits, check firewall rules, or enumerate services for baseline assessments.

> Example: `audit-firewall.sh`, `check-ports.sh`

---

### 5. **Maintenance / Log Management Scripts**
Scripts used for log rotation, archiving, or housekeeping.

> Example: `log-cleanup.sh`, `archive-logs.sh`

---

## Usage

Scripts are designed to be executed via the Bash shell. Ensure the executable bit is set:

```bash
chmod +x <script-name>.sh
./<script-name>.sh
```