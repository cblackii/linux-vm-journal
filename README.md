# Linux VM Journal — Ubuntu on macOS

## Overview

I created an Ubuntu Linux virtual machine on an Apple-silicon Mac for Linux learning and experimentation.

## Environment

- **Host operating system:** macOS 26.5.2
- **Host architecture:** Apple silicon (`arm64`)
- **Virtualization software:** QEMU 11.0.2
- **Guest operating system:** Ubuntu 24.04.4 LTS
- **Guest architecture:** ARM64 (`aarch64`)
- **Virtual CPUs:** 2
- **Memory:** 4 GB
- **Maximum virtual disk size:** 20 GB
- **Networking:** NAT
- **SSH endpoint:** `localhost:2222`

## Creation Process

1. Confirmed that the Mac uses Apple-silicon architecture.
2. Installed QEMU through Homebrew.
3. Downloaded the official Ubuntu 24.04 ARM64 cloud image.
4. Expanded the virtual disk to a maximum capacity of 20 GB.
5. Created a cloud-init configuration for the initial Ubuntu user and SSH service.
6. Configured QEMU to use Apple's hardware virtualization framework.
7. Started the VM and confirmed that Ubuntu completed its first boot.
8. Connected to the VM through SSH.
9. Verified the operating system and architecture:

```text
Ubuntu 24.04.4 LTS
aarch64
```

## Connecting to the VM

```bash
ssh -p 2222 ubuntu@localhost
```

## Runtime Files

The following local runtime files were created but are intentionally not stored in this repository:

- `ubuntu-24.04-arm64.qcow2` — virtual machine disk
- `cloud-init.iso` — first-boot configuration disk
- `cloud-init/user-data` — Ubuntu user and service configuration
- `cloud-init/meta-data` — VM identity and hostname
- `start-linux-lab.sh` — VM startup script
- `stop-linux-lab.sh` — VM shutdown script
- `linux-lab.pid` — running process identifier
- `console.log` — VM console output

These files remain local because this repository documents the learning experience rather than distributing the complete virtual machine.

## Notes

- ARM64 Ubuntu was selected to match the Mac's Apple-silicon architecture.
- The virtual disk is dynamically allocated, so its physical size grows as data is added.
- SSH is forwarded only to the Mac's local interface.
- QEMU uses Apple's Hypervisor framework for hardware-assisted virtualization.
