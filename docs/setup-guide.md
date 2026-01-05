# Home Security Lab - Setup Guide

## Host System Specifications

**Hardware:**
- CPU: AMD Ryzen 9 9900X (12-Core, 24 threads)
- RAM: 30GB
- Storage: 207GB available
- OS: Debian Linux (Trixie)

**Why This Matters:**
With these specs, we can run multiple VMs simultaneously:
- 3-4 VMs comfortably with 8GB RAM each
- Full network simulation with monitoring
- Resource-intensive tools like Wireshark packet analysis

## Virtualization Choice: VirtualBox

**Why VirtualBox over KVM?**
- Better compatibility with pre-built security VMs
- Easier snapshot management
- More documentation available for security labs
- Cross-platform (can share configs with Windows/Mac users)

## Installation Steps

### 1. VirtualBox Installation
```bash
# Added Oracle VirtualBox repository
# Installed VirtualBox 7.1
# Installed Extension Pack for advanced features
```

**Date:** [Your date here]

### 2. Kali Linux VM Setup
Status: In Progress
- Downloading Kali Linux 2025.1 VirtualBox image
- Size: ~3.5GB

### 3. Network Configuration (Planned)
- NAT Network for VM communication
- Host-only adapter for isolated testing
- Bridged adapter for external network testing

## Next Steps
- [ ] Import Kali Linux into VirtualBox
- [ ] Configure VM resources (8GB RAM, 4 CPUs)
- [ ] Create snapshots before making changes
- [ ] Set up NAT network
- [ ] Download Metasploitable 2

## Security Notes
⚠️ All vulnerable VMs will be isolated from the main network
⚠️ Never expose Metasploitable to the internet
⚠️ Always use snapshots before testing exploits

