# Northstar Engineering & Industrial Solutions

## VLAN Design and Network Segmentation

**Document Version:** 1.3
**Project Status:** Design Complete; Implementation Pending

## 1. Overview

The network uses VLANs to separate departments, infrastructure, and device categories into distinct broadcast domains.

Inter-VLAN communication will be controlled according to business and security requirements. The specific access-control implementation will be determined during network configuration.

## 2. VLAN Assignments

| VLAN ID | VLAN Name | Purpose |
|---:|---|---|
| 10 | ENGINEERING | Engineering department |
| 20 | IT | IT department |
| 30 | OPERATIONS | Operations department |
| 40 | HR | Human Resources |
| 50 | SERVERS | Centralized enterprise services |
| 60 | MANAGEMENT | Network device management |
| 70 | VOICE | Reserved for future use |
| 80 | SECURITY-IOT | Cameras and access-control devices |
| 90 | PRINTERS | Network printers |
| 100 | BYOD | Personally owned employee devices |
| 110 | GUEST | Visitor wireless access |
| 120 | CONTRACTORS | Authorized contractor access |

VLAN 70 is reserved but unassigned. Employees will use their laptops for Microsoft Teams voice and video. Dedicated desk phones are not included in the current design.

## 3. Wireless Networks

Four wireless SSIDs are planned:

| SSID | VLAN Assignment | Purpose |
|---|---:|---|
| Northstar-Corporate | 10–40 | Company-managed employee devices |
| Northstar-BYOD | 100 | Personal employee devices |
| Northstar-Guest | 110 | Visitor internet access |
| Northstar-Contractor | 120 | Authorized contractor access |

The corporate SSID serves the Engineering, IT, Operations, and HR networks.

## 4. Segmentation Objectives

The network is designed around the following access requirements:

- Departmental networks remain logically separated.
- Network management access is restricted to authorized IT administrators.
- Security and IoT devices are limited to required monitoring and management resources.
- Printers are accessible only to authorized users and networks.
- BYOD devices remain separate from company-managed devices.
- Guest devices receive internet access without access to internal company resources.
- Contractors receive access only to authorized resources.

These objectives will guide the implementation of network access controls.

## 5. Implementation Status

- [x] VLAN assignments established.
- [x] Wireless SSIDs and VLAN associations planned.
- [x] Segmentation objectives documented.
- [ ] Configure VLANs and switch ports.
- [ ] Configure trunk links and spanning tree.
- [ ] Configure inter-VLAN routing.
- [ ] Implement and test network access controls.

**Current Status:** VLAN and wireless design complete. Configuration and testing remain pending.