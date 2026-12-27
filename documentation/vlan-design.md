# Northstar Engineering & Industrial Solutions

## VLAN Design and Network Segmentation

**Document Version:** 1.6
**Project Status:** Layer 2 Implementation Complete; Layer 3 Implementation in progress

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
| 999 | Native | Dedicated native VLAN for switch trunk links |

VLAN 70 is reserved but unassigned. Employees will use their laptops for Microsoft Teams voice and video. Dedicated desk phones are not included in the current design.

VLAN 999 is reserved exclusively as the native VLAN for 802.1Q trunk links. It is not intended for endpoint access, DHCP services, or normal network traffic.

## 3. Wireless Networks

Four wireless SSIDs are planned:

| SSID | VLAN Assignment | Purpose |
|---|---:|---|
| Northstar-Corporate | 10–40 | Company-managed employee devices |
| Northstar-BYOD | 100 | Personal employee devices |
| Northstar-Guest | 110 | Visitor internet access |
| Northstar-Contractor | 120 | Authorized contractor access |

The corporate SSID serves the Engineering, IT, Operations, and HR networks.

## 4. Switch Port Assignments and Trunking

Department endpoint ports are configured as access ports:

| Switch | Interface | Assigned VLAN | Connected Endpoint |
|---|---|---:|---|
| ASW1 | E0/2 | 10 | Engineering |
| ASW1 | E0/3 | 20 | IT |
| ASW2 | E0/2 | 30 | Operations |
| ASW2 | E0/3 | 40 | HR |

Access switches connect to both distribution switches through redundant 802.1Q trunk links.

| Distribution Switch | Access Switch | Interface |
|---|---|---|
| DSW1 | ASW1 | G0/1 |
| DSW2 | ASW1 | G0/2 |
| DSW1 | ASW2 | G0/2 |
| DSW2 | ASW2 | G0/1 |

The trunk links allow VLANs 10–120 and VLAN 999, with VLAN 999 configured as the native VLAN.

The AP uplink on DSW1 G1/2 is configured as a restricted trunk carrying VLANs 10, 20, 30, 40, 60, 100, 110, 120, and 999. VLAN 60 provides AP management connectivity, while the remaining permitted VLANs support wireless client networks.

The CML topology uses a single AP node as a logical representation of the eight planned physical wireless access points (APs 1–8). Due to CML node limitations, the eight APs are not individually emulated. The management addressing plan reserves a separate address for each physical AP.

The distribution switches are interconnected through a two link LACP EtherChannel using G1/0 and G1/1 on each switch. Port-Channel1 operates as an 802.1Q trunk carrying VLANs 10–120 and 999, with VLAN 999 as the native VLAN.

## 5. Segmentation Objectives

The network is designed around the following access requirements:

- Departmental networks remain logically separated.
- Network management access is restricted to authorized IT administrators.
- Security and IoT devices are limited to required monitoring and management resources.
- Printers are accessible only to authorized users and networks.
- BYOD devices remain separate from company-managed devices.
- Guest devices receive internet access without access to internal company resources.
- Contractors receive access only to authorized resources.

These objectives will guide the implementation of network access controls.

## 6. Implementation Status

- [x] VLAN assignments established.
- [x] Wireless SSIDs and VLAN associations planned.
- [x] Segmentation objectives documented.
- [x] VLANs created on all four switches.
- [x] Department access ports configured.
- [x] Access to distribution trunk links configured and verified.
- [x] AP uplink trunk configured and verified.
- [x] LACP EtherChannel established and verified.
- [x] EtherChannel trunk configured and verified.
- [x] Rapid PVST+ enabled on all four switches.
- [x] DSW1 configured as root primary and DSW2 as root secondary for the planned VLANs.
- [x] Redundant uplink roles verified on ASW1 and ASW2.
- [x] Loop Guard enabled globally on all four switches.
- [x] Layer 3 SVIs configured on DSW1 and DSW2 for the VLANs.
- [x] BPDU Guard enabled on department endpoint access ports.
- [ ] Configure and verify VRRP gateway redundancy.
- [ ] Implement and test network access controls.
- [ ] Test inter-VLAN connectivity, wireless connectivity, and segmentation.

**Current Status:** VLAN and Layer 2 implementation complete. Rapid PVST+ configuration, normal-operation STP behavior, and redundant uplink roles verified. Layer 3 SVIs configured and operational on both distribution switches. VRRP gateway redundancy, network access controls, and functional connectivity testing remain pending.
