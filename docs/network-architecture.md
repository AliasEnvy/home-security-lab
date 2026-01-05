# Lab Network Architecture

## Network Topology
```
┌─────────────────────────────────────────────────────────────┐
│                     Host System (Debian)                     │
│                    192.168.1.x (Your LAN)                    │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┴─────────────────────┐
        │      VirtualBox NAT Network: 10.0.2.0/24  │
        └─────────────────────┬─────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   ┌────▼────┐          ┌────▼────┐          ┌────▼────┐
   │  Kali   │          │ Meta-   │          │ DVWA    │
   │ Linux   │─────────▶│ sploit  │◀─────────│ Target  │
   │ Attack  │          │ able-2  │          │         │
   │         │          │ Target  │          │         │
   └─────────┘          └─────────┘          └─────────┘
   10.0.2.10            10.0.2.20            10.0.2.30
```

## VM Specifications

| VM Name | OS | RAM | CPU | IP | Purpose |
|---------|-----|-----|-----|-----|---------|
| Kali-Primary | Kali Linux 2024.4 | 8GB | 4 cores | 10.0.2.10 | Attack platform |
| Metasploitable2 | Ubuntu 8.04 | 2GB | 2 cores | 10.0.2.20 | Vulnerable target |
| DVWA-Target | Ubuntu + LAMP | 2GB | 2 cores | 10.0.2.30 | Web app testing |

## Network Isolation Strategy

**Why NAT Network?**
- VMs can communicate with each other
- VMs can access internet (for updates/tools)
- VMs are isolated from host network
- Host cannot directly access VMs (security)

**Security Rules:**
1. ⚠️ Never bridge vulnerable VMs to physical network
2. ⚠️ Take snapshots before running exploits
3. ⚠️ Shut down VMs when not in use
4. ⚠️ No sensitive data in VMs

## Future Expansion
- [ ] Security Onion (IDS/IPS monitoring)
- [ ] Windows 10 target VM
- [ ] Isolated "DMZ" network for web servers
- [ ] VPN tunnel testing environment

