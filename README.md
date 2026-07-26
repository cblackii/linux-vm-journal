# Linux VM Journal

## Overview

This repository documents my hands-on Linux infrastructure journey, focusing on virtual machine deployment, Linux system administration, secure configuration, troubleshooting, and operational best practices.

The purpose of this project is to build foundational skills required for Cloud Engineering, DevOps, and DevSecOps environments by understanding the operating system and infrastructure layers that support modern applications.

---

# Project Objectives

- Deploy and manage a Linux virtual machine
- Understand virtualization concepts
- Build Linux administration fundamentals
- Configure secure remote access
- Practice infrastructure troubleshooting
- Document technical processes and lessons learned
- Apply DevSecOps security principles
- Build repeatable infrastructure workflows

---

# Environment Overview

## Host Environment

- Host Operating System: macOS
- Host Architecture: ARM64 (Apple Silicon)
- Virtualization Platform: QEMU
- Guest Operating System: Ubuntu Linux LTS
- Remote Access: SSH

---

# Architecture

```text
Developer Workstation
        |
        |
        v
+----------------------+
| macOS Host System    |
| ARM64 Architecture   |
+----------------------+
        |
        |
        v
+----------------------+
| QEMU Virtual Machine |
| Virtualized Linux    |
+----------------------+
        |
        |
        v
+----------------------+
| Ubuntu Linux Server  |
| SSH Enabled          |
+----------------------+
