# Automated Linux Security Monitoring and Incident Response

## Project Overview

Automated Linux Security Monitoring and Incident Response is a security monitoring project designed to monitor Linux servers, identify suspicious activities, detect unauthorized changes, and generate security alerts.

The project combines DevOps automation, Linux system administration, network scanning, and cybersecurity monitoring.

## Objectives

- Automate Linux server configuration and security hardening.
- Monitor server health and availability.
- Detect unauthorized open ports and suspicious network services.
- Identify SSH brute-force attempts.
- Detect unauthorized user and privilege changes.
- Monitor file integrity using SHA-256.
- Generate security alerts and automated reports.

## Technologies Used

| Technology | Purpose |
|---|---|
| Linux | Server operating system |
| AWS EC2 / VPC | Cloud infrastructure |
| Ansible | Configuration management and automation |
| Nagios Core | Server health monitoring |
| NRPE | Remote monitoring checks |
| Nmap | Network scanning and port detection |
| Python | Event processing and reporting |
| Bash | Security monitoring scripts |
| systemd | Scheduled monitoring and automation |
| Apache | Web-based monitoring access |

## System Architecture

The project uses three main Linux machines inside a private AWS Virtual Private Cloud (VPC):

1. **Linux Server 01:** Production workload and monitoring target.
2. **Security Monitor:** Central controller running Ansible, Nagios Core and the alert engine.
3. **Linux Server 02:** Test server and security auditing target.

Secure SSH communication is used between the monitoring server and the target machines.

## Key Features

### 1. Automated Configuration with Ansible
- Installs required packages.
- Configures SSH security.
- Applies firewall policies.
- Deploys NRPE and monitoring tools.
- Supports idempotent configuration.

### 2. Server Monitoring with Nagios
- Monitors connectivity and SSH.
- Checks CPU load and disk usage.
- Monitors processes, users and memory.
- Classifies results as OK, WARNING, CRITICAL or UNKNOWN.

### 3. Network Security Auditing with Nmap
- Scans network ports.
- Detects running services.
- Compares discovered ports against an approved baseline.
- Identifies unexpected open ports.

### 4. Host Intrusion Detection
- Detects repeated failed SSH login attempts.
- Identifies unauthorized user accounts.
- Monitors sudo group membership changes.
- Detects file modifications using SHA-256 hashes.

### 5. Automated Incident Response
- Processes and correlates security events.
- Uses a 15-minute notification cooldown.
- Generates security notifications.
- Uses systemd timers for scheduled monitoring.
- Generates HTML, JSON and text reports.

## Testing and Validation

The project documentation reports 10 successful test scenarios covering:

- Server availability (PING and SSH).
- Port scanning and detection.
- SSH brute-force detection.
- Unauthorized user detection.
- Sudo group monitoring.
- File integrity checking.
- Exit code validation.
- Notification cooldown.
- Ansible idempotency.
- Watchdog functionality.

**Reported result: 10/10 test scenarios passed.**

## Project Workflow

1. Ansible configures and hardens Linux servers.
2. Nagios monitors server health.
3. Nmap scans for unexpected open ports.
4. Python and Bash sensors detect suspicious activities.
5. Security events are processed and notifications are generated.
6. systemd timers automate monitoring and daily reporting.

## Learning Outcomes

- Linux server administration.
- DevOps and Infrastructure as Code (IaC).
- Ansible automation.
- Nagios monitoring and NRPE integration.
- Network security auditing.
- Host-based intrusion detection.
- Python and Bash scripting.
- Automated incident reporting.

## Conclusion

This project demonstrates an automated approach to Linux security monitoring by combining configuration management, infrastructure monitoring, network auditing and incident detection.

It aims to reduce manual monitoring effort and improve visibility into potential security threats across Linux servers.

---

**Project Category:** DevOps / Linux Administration / Cybersecurity

**Note:** Update the setup instructions and configuration details according to the actual project files before publishing.