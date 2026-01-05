# Home Security Lab - Setup Guide

## Host System Specifications

**Hardware:**
- CPU: AMD Ryzen 9 9900X (12 cores / 24 threads)
- RAM: 32 GB (≈30.4 GB usable)
- GPU: NVIDIA GeForce RTX 5070 + AMD Radeon iGPU
- Storage (root partition): ~207 GB available
- Additional Storage: ~2.7 TB total across NVMe + SSD + HDD
- Network: 2.5 GbE (Realtek RTL8125) + Wi-Fi 6 (MediaTek MT7922)
- Audio: PipeWire (ALSA kernel backend)

**Software:**
- OS: Debian GNU/Linux 13 (Trixie – testing)
- Kernel: 6.12.57+deb13-amd64
- Desktop: Cinnamon 6.4.10
- Display Server: Wayland (XWayland enabled)

**Why This Matters:**
With these specs, the host can safely run:
- 2–3 virtual machines with 6–8 GB RAM each
- Internal attack/defense lab networks
- Packet capture and analysis (Wireshark, tcpdump)
- Snapshot-heavy testing workflows without performance loss

## Virtualization Choice: VirtualBox

**Why VirtualBox over KVM?**
- Excellent compatibility with pre-built security VMs (Kali, Metasploitable)
- Simple snapshot and rollback workflow
- Large amount of security-lab-focused documentation
- Cross-platform parity (configs transferable to Windows/macOS)

> Note: Debian Testing (Trixie) may require VirtualBox DKMS modules to be rebuilt after kernel updates.

## Installation Steps

### 1. VirtualBox Installation
```bash
sudo apt install -y virtualbox virtualbox-dkms

