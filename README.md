
# SIFT Workstation on Apple Silicon (ARM64)

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04.5_LTS-E95420?logo=ubuntu&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-ARM64-blue)
![Platform](https://img.shields.io/badge/Platform-Apple_Silicon-black?logo=apple)
![VMware](https://img.shields.io/badge/VMware-Fusion-607078?logo=vmware)
![Cast](https://img.shields.io/badge/Cast-v1.0.42-blue)
![DFIR](https://img.shields.io/badge/Discipline-DFIR-red)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

This repository documents the deployment of the SANS Investigative Forensic Toolkit (SIFT) Workstation on Ubuntu 24.04.5 LTS ARM64, virtualized using VMware Fusion on Apple Silicon.

Rather than relying on a preconfigured x86-64 virtual appliance, this project utilizes a native ARM64 Ubuntu installation and the Cast configuration utility to deploy the SIFT forensic environment.

The resulting virtual machine provides a foundation for digital forensics, incident response, artifact analysis, and cybersecurity research.

## Table of Contents

- [Deployment Status](#deployment-status)
- [Environment](#environment)
- [Deployment Architecture](#deployment-architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Post-Installation Validation](#post-installation-validation)
- [Known Limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Project Roadmap](#project-roadmap)
- [Technical Competencies](#technical-competencies)
- [References](#references)
- [License](#license)

## Deployment Status

| Component | Status |
|---|---|
| Ubuntu ARM64 deployment | Complete |
| VMware Fusion configuration | Complete |
| Cast v1.0.42 installation | Complete |
| SIFT Workstation deployment | Complete |
| Individual forensic tool validation | Pending |
| Forensic workflow testing | Planned |

**Initial deployment:** December 2026

## Environment

| Component | Configuration |
|---|---|
| Host Hardware | Apple Silicon Mac |
| Host Operating System | macOS |
| Hypervisor | VMware Fusion |
| Guest Operating System | Ubuntu 24.04.5 LTS |
| Ubuntu Codename | Noble Numbat |
| Guest Architecture | ARM64 / AArch64 |
| Installation Utility | Cast v1.0.42 |
| Configuration Management | SaltStack |
| Forensic Distribution | SANS SIFT Workstation |

## Deployment Architecture

```mermaid
flowchart TD
    A[Apple Silicon Mac] --> B[macOS]
    B --> C[VMware Fusion]
    C --> D[Ubuntu 24.04.5 LTS ARM64]
    D --> E[Cast v1.0.42]
    E --> F[Team DFIR SaltStack Configuration]
    F --> G[SIFT Workstation]
    G --> H[Digital Forensics and Incident Response]
```

This deployment uses native ARM64 virtualization rather than x86-64 emulation.

## Prerequisites

- Apple Silicon Mac
- VMware Fusion
- Ubuntu ARM64 installation image
- Internet connectivity
- Administrative privileges within Ubuntu
- Sufficient storage for forensic tools and evidence files

### Recommended Virtual Machine Resources

The following represents a suggested starting configuration rather than a minimum system requirement.

| Resource | Recommended Allocation |
|---|---|
| Virtual CPUs | 4 |
| Memory | 8 GB or greater |
| Virtual Disk | 80–100 GB or greater |
| Network | NAT / Shared Networking |
| Architecture | ARM64 |

Additional memory and storage may be required for memory analysis, disk image processing, and timeline generation.

## Installation

### 1. Download Ubuntu

Download the Ubuntu 24.04.5 LTS ARM64 installation image from the official Ubuntu release repository.

**Download:** [Ubuntu 24.04 LTS Release Images](https://cdimage.ubuntu.com/ubuntu/releases/noble/release/)

> [!IMPORTANT]
> Select the ARM64 installation image. AMD64 images are intended for x86-64 systems and are not suitable for native virtualization on Apple Silicon.

Verify the installation image against the published Ubuntu checksums before use.

### 2. Create the Virtual Machine

Within VMware Fusion:

1. Create a new virtual machine.
2. Select the downloaded Ubuntu ARM64 ISO.
3. Configure the virtual CPU, memory, storage, and networking.
4. Complete the Ubuntu installation.
5. Restart the virtual machine.

Verify the installed operating system:

```bash
cat /etc/os-release
```

Confirm the system architecture:

```bash
uname -m
dpkg --print-architecture
```

Expected output:

```text
aarch64
arm64
```

### 3. Prepare the Operating System

The following preparation steps are recommended before deploying SIFT.

Update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

Ensure the required download utilities are installed:

```bash
sudo apt install -y wget ca-certificates
```

Reboot if required by the updates:

```bash
sudo reboot
```

### 4. Download Cast

Cast is a command-line utility developed by Erik Kristensen for deploying compatible SaltStack-based distributions, including SIFT Workstation and REMnux.

This deployment uses Cast v1.0.42.

Download the ARM64 Debian package:

```bash
wget https://github.com/ekristen/cast/releases/download/v1.0.42/cast-v1.0.42-linux-arm64.deb
```

**Release:** [Cast v1.0.42](https://github.com/ekristen/cast/releases/tag/v1.0.42)

### 5. Verify Package Integrity

Package integrity verification is recommended before installation.

Download the published checksum file:

```bash
wget https://github.com/ekristen/cast/releases/download/v1.0.42/checksums.txt
```

Validate the downloaded Debian package:

```bash
grep 'cast-v1.0.42-linux-arm64.deb$' checksums.txt | sha256sum -c -
```

Expected result:

```text
cast-v1.0.42-linux-arm64.deb: OK
```

For stronger authenticity assurance, verify the checksum file using the publisher's signature and trusted verification key.

### 6. Install Cast

Install the downloaded Debian package:

```bash
sudo dpkg -i cast-v1.0.42-linux-arm64.deb
```

If unresolved package dependencies are encountered:

```bash
sudo apt --fix-broken install
```

Alternatively, install the local package using APT:

```bash
sudo apt install ./cast-v1.0.42-linux-arm64.deb
```

Verify the installation:

```bash
cast --version
```

Confirm the installed package:

```bash
dpkg -l cast
```

The installed Cast version should be `1.0.42`.

### 7. Deploy SIFT Workstation

Use Cast to deploy the SIFT Workstation configuration from the official Team DFIR SaltStack repository.

```bash
sudo cast install teamdfir/sift-saltstack
```

Cast handles the installation and configuration of applicable forensic utilities, supporting libraries, system packages, and workstation settings.

The installation process requires internet connectivity to retrieve packages and dependencies.

After installation, reboot the virtual machine:

```bash
sudo reboot
```

### 8. Create a Baseline Snapshot

Following installation and validation, create a VMware Fusion snapshot.

Suggested snapshot name:

```text
SIFT-ARM64-Baseline
```

This provides a recovery point before subsequent tool installations, package upgrades, or forensic laboratory exercises.

## Post-Installation Validation

Successful deployment does not necessarily establish that every forensic utility is operational on ARM64.

The following checks provide a starting point for validating individual components.

### System Verification

```bash
cat /etc/os-release
uname -m
dpkg --print-architecture
cast --version
```

### Forensic Tool Verification

| Tool | Purpose | Verification Command | Status |
|---|---|---|---|
| The Sleuth Kit | File system analysis | `fls -V` | Pending |
| MMLS | Partition analysis | `mmls -V` | Pending |
| Volatility 3 | Memory forensics | `vol --help` | Pending |
| Plaso | Timeline generation | `log2timeline.py --version` | Pending |
| Psort | Timeline processing | `psort.py --version` | Pending |
| YARA | Artifact identification | `yara --version` | Pending |
| Bulk Extractor | Artifact extraction | `bulk_extractor -V` | Pending |
| ExifTool | Metadata extraction | `exiftool -ver` | Pending |
| Hashdeep | File integrity verification | `hashdeep -V` | Pending |
| Wireshark CLI | Network traffic analysis | `tshark --version` | Pending |

These commands are proposed validation checks. Executable names and availability may differ depending on the installed package versions.

Functional validation against known forensic datasets will be documented separately.

## Known Limitations

### ARM64 Compatibility

Although Ubuntu and Cast support ARM64, individual SIFT utilities and their dependencies may not provide equivalent support across ARM64 and x86-64 architectures.

Potential limitations include:

- Dependencies unavailable in ARM64 package repositories.
- Utilities distributed exclusively as x86-64 binaries.
- Architecture-specific compilation requirements.
- Differences in available package versions.
- Partial installation of forensic tool collections.

This repository documents an independently deployed ARM64 environment and does not represent certification of complete SIFT compatibility.

### Reproducibility

The Cast version is explicitly identified for this deployment. However, the SIFT configuration and underlying Ubuntu packages are not currently pinned to specific releases.

Future deployments may produce differences in installed packages, versions, or available functionality.

## Troubleshooting

### Cast v1.0.44 Download Failure

An attempt to upgrade Cast from v1.0.42 to v1.0.44 encountered an HTTP 404 error when requesting the ARM64 Debian package.

| Item | Details |
|---|---|
| Installed Version | 1.0.42 |
| Target Version | 1.0.44 |
| Architecture | ARM64 |
| Error | HTTP 404 Not Found |
| Resolution | Retain working v1.0.42 installation |

The existing Cast installation was retained rather than introducing an untested source compilation or modifying the working SIFT environment.

### Package Dependency Issues

If a Debian package installation fails because of unresolved dependencies:

```bash
sudo apt update
sudo apt --fix-broken install
```

### Architecture Verification

If an installation fails because of an incompatible package architecture:

```bash
dpkg --print-architecture
```

Inspect the architecture of the downloaded Debian package:

```bash
dpkg-deb --field cast-v1.0.42-linux-arm64.deb Architecture
```

Both should identify the architecture as `arm64`.

## Project Roadmap

### Phase 1 — Environment Deployment

- [x] Deploy Ubuntu 24.04.5 LTS ARM64
- [x] Configure VMware Fusion virtual machine
- [x] Download Cast v1.0.42
- [x] Install Cast
- [x] Deploy SIFT Workstation
- [x] Document deployment methodology
- [ ] Create and document baseline snapshot
- [ ] Document actual virtual hardware allocation

### Phase 2 — Tool Validation

- [ ] Inventory installed forensic utilities
- [ ] Record installed tool versions
- [ ] Identify ARM64 compatibility limitations
- [ ] Develop automated validation script
- [ ] Test utilities against known forensic datasets
- [ ] Document architecture-specific workarounds

### Phase 3 — Forensic Laboratory Exercises

- [ ] Disk image acquisition and analysis
- [ ] File system and partition analysis
- [ ] Deleted file recovery
- [ ] Memory analysis with Volatility 3
- [ ] Timeline generation with Plaso
- [ ] Windows artifact analysis
- [ ] Network traffic analysis
- [ ] YARA rule development
- [ ] Incident response investigation workflows

## Technical Competencies

This project demonstrates practical application of:

- Linux system administration
- ARM64 virtualization
- VMware Fusion configuration
- Debian package management
- Command-line troubleshooting
- Infrastructure configuration automation
- Digital forensics laboratory development
- Software dependency management
- Technical documentation
- Deployment reproducibility

## References

### Operating System and Virtualization

- [Ubuntu Release Images](https://cdimage.ubuntu.com/ubuntu/releases/noble/release/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)

### SIFT Workstation

- [SANS SIFT Workstation](https://www.sans.org/tools/sift-workstation)
- [Team DFIR SIFT Repository](https://github.com/teamdfir/sift)
- [SIFT SaltStack Repository](https://github.com/teamdfir/sift-saltstack)

### Cast

- [Cast GitHub Repository](https://github.com/ekristen/cast)
- [Cast Documentation](https://ekristen.github.io/cast/)
- [Cast v1.0.42 Release](https://github.com/ekristen/cast/releases/tag/v1.0.42)

## Author

**Steven Thomas**

Cybersecurity | Digital Forensics | Incident Response

GIAC Certifications: GFACT | GSEC | GCIH

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Steven_Thomas-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/srthomascybersecurity/)

## License

Original documentation, scripts, and other materials in this repository are released under the [MIT License](LICENSE).

Third-party software, including Ubuntu, Cast, SIFT Workstation, and individual forensic utilities, remains subject to its respective licensing terms.

## Disclaimer

This repository independently documents a cybersecurity laboratory environment intended for educational, research, and authorized digital forensic activities.

It is not an official publication of, nor affiliated with or endorsed by, SANS Institute, Team DFIR, Canonical, Apple, or VMware.
