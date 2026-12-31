# Secure Home Network Project

## Project Overview

This project demonstrates the design and implementation of a secure home network using physical networking equipment. The network incorporates VLAN segmentation, access control policies and centralised wireless infrastructure management.

While primarily designed for residential use, the underlying architecture could also be adapted to support a small business environment.

## Hardware and Technologies

- TP-Link ER605 Gigabit VPN Router
- TP-Link TL-SG105PE Managed PoE Switch
- Ubiquiti UniFi U6 Mesh Access Point
- UniFi Network Application
- Windows Management Workstation
- Custom 3D-Printed Networking Rack

## Technical Skills Demonstrated

- Network design and implementation
- IPv4 addressing and subnetting
- IEEE 802.1Q VLAN configuration
- Trunk and access port configuration
- Inter-VLAN routing
- Access control lists (ACLs)
- DHCP configuration
- Wireless network management
- Network troubleshooting
- Security testing and validation

## Network Segmentation

| VLAN | Network | Purpose |
|------|---------|---------|
| 10 | IT | IT administration |
| 20 | USER | General household users |
| 30 | GUEST | Isolated guest access |
| 40 | IoT | Internet of Things devices |
| 50 | SERVERS | Planned server infrastructure |
| 99 | MGMT | Infrastructure management |

## Testing and Validation

Testing was conducted to validate wireless VLAN assignments, IP addressing, access control policies and internet connectivity.

The project includes 26 recorded validation tests and 35 figures documenting the implementation and testing process.

## Wireless Performance

| Network | Download | Upload |
|---------|----------|--------|
| IT | 507.61 Mbps | 47.43 Mbps |
| USER | 482.85 Mbps | 47.23 Mbps |
| IoT | 49.59 Mbps | 21.60 Mbps |

## Future Improvements

- Deployment of a dedicated Proxmox virtualisation server.
- Migration of the UniFi Network application.
- Implementation of server infrastructure.
- Further network security and performance testing.

## Project Documentation

[View Full Project Report (PDF)](https://github.com/joshkerley/IT-Portfolio/blob/main/Secure-Home-Network/Project-Secure-Home-Network.pdf)

Sensitive information has been redacted for public release.
