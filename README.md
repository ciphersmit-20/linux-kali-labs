# Linux & Kali Lab

A hands-on Linux learning and experimentation repository covering Linux administration, Kali Linux troubleshooting, networking fundamentals, packet analysis, and local networking experiments.

This repository documents practical learning experiences alongside my Computer Networks, Linux systems, and cybersecurity preparation.

The focus is on understanding how things work internally, investigating real-world issues, documenting root causes, and learning through hands-on experimentation.

> **Disclaimer:** All labs, scans, and packet captures in this repository are performed strictly inside isolated local virtual machines and networks I own.

## Repository Structure

| Folder | Focus |
| :--- | :--- |
| `troubleshooting/` | Real-world Kali VM issues, root-cause investigations, debugging processes, and fixes |
| `linux-fundamentals/` | CLI workflows, SSH, networking commands, permissions, processes, and services |
| `packet-analysis/` | Wireshark / `tcpdump` captures and packet-header walkthroughs |
| `recon-and-scanning/` | Local lab enumeration, network discovery, and port-scanning experiments |
| `screenshots/` | Supporting terminal outputs, screenshots, and diagrams |

## Troubleshooting Log Index

A collection of actual problems encountered while working with Linux, along with the investigation process, commands used, observed outputs, explanations, and resolutions.

| # | Issue | Environment | Root Cause / Fix | Log |
| :--- | :--- | :--- | :--- | :--- |
| 01 | Kali VM black screen after boot | Kali Linux / VirtualBox | Missing XKB keyboard rules caused Xorg initialization to fail. Restored `xkb-data` using a cached `.deb` package and restarted LightDM. | [01-kali-vm-boot-and-lightdm-recovery.md](./troubleshooting/01-kali-vm-boot-and-lightdm-recovery.md) |
| 02 | PyInstaller package ownership conflict | Kali Linux / APT / dpkg | Removed the obsolete conflicting hooks package and installed its replacement through APT dependency repair. | Documented in Issue 01 |

## Learning Areas

### Linux Administration
- Linux filesystem hierarchy
- Package management using APT and dpkg
- Systemd services and service management
- File permissions and ownership
- Process management and system monitoring
- Linux command-line workflows

### Networking Fundamentals
- TCP/IP fundamentals
- Socket programming concepts
- Network interfaces and routing
- Ports and active connections
- SSH architecture and authentication
- Network troubleshooting

### Packet Analysis
- Wireshark fundamentals
- `tcpdump` usage
- TCP connection establishment
- Packet headers and protocol analysis
- Network traffic inspection

### Cybersecurity & Local Labs
- Local network enumeration
- Port scanning
- Service discovery
- Understanding network exposure
- Controlled security experiments

## Documentation Approach

Each troubleshooting journal aims to capture:

1. **Problem Description** – What happened and what symptoms appeared?
2. **Environment** – OS, VM configuration, tools, and relevant context.
3. **Investigation** – Commands executed and why they were used.
4. **Observed Output** – Important terminal outputs and error messages.
5. **Root Cause** – What actually caused the issue, based on available evidence.
6. **Resolution** – Steps taken to fix the problem.
7. **Technical Explanation** – Understanding the underlying Linux mechanisms.
8. **Key Learnings** – What the incident taught me.

The objective is to document not just the solution, but the reasoning and investigation behind it.

## Tools & Environment

| Tool | Purpose |
| :--- | :--- |
| Kali Linux | Primary Linux learning environment |
| Oracle VirtualBox | Virtual machine environment |
| Bash / Zsh | Command-line interaction |
| Git & GitHub | Version control and documentation |
| Wireshark | Packet analysis |
| tcpdump | Command-line packet capture |
| Netcat | TCP/UDP communication experiments |
| g++ | C/C++ compilation |
| systemctl / journalctl | Service management and system logging |
| APT / dpkg | Package management |

## Objective

Build strong practical foundations in Linux administration, operating systems, networking, and cybersecurity through continuous experimentation.

**Learn by doing. Investigate before fixing. Understand before memorising. Document everything.**