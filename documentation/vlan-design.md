# Northstar Engineering & Industrial Solutions
## VLAN Design and Network Segmentation

**Project:** Enterprise Network Design and Implementation  
**Status:** Proposed Design  
**Version:** 1.2  
**Last Updated:** December 2026

## 1. Design Overview

The Northstar network will use VLANs to separate departments, infrastructure, and device categories into distinct broadcast domains.

Inter-VLAN communication will be controlled through routing policies and access control lists (ACLs). VLAN separation alone does not provide complete security.

## 2. Proposed VLAN Assignments

| VLAN ID | VLAN Name | Purpose |
|---:|---|---|
| 10 | ENGINEERING | Engineering department |
| 20 | IT | IT department |
| 30 | OPERATIONS | Operations department |
| 40 | HR | Human Resources |
| 50 | SERVERS | Centralized server infrastructure |
| 60 | MANAGEMENT | Network device management |
| 70 | VOICE | IP telephones |
| 80 | SECURITY-IOT | Cameras and access-control devices |
| 90 | PRINTERS | Network printers |
| 100 | BYOD | Personally owned employee devices |
| 110 | GUEST | Visitors and customers |
| 120 | CONTRACTORS | Authorized contractor devices |

## 3. Wireless Network Design

Four wireless SSIDs are proposed:

| SSID | VLAN Assignment | Purpose |
|---|---|---|
| Northstar-Corporate | VLANs 10–40 | Company-managed devices |
| Northstar-BYOD | VLAN 100 | Personal employee devices |
| Northstar-Guest | VLAN 110 | Visitor internet access |
| Northstar-Contractor | VLAN 120 | Authorized contractor access |

The corporate wireless network may use 802.1X authentication with RADIUS and dynamic VLAN assignment.

## 4. Segmentation and Access Policies

The following policies will guide inter-VLAN access:

- Department VLANs: Access only to authorized internal services and resources.
- Servers: Provide approved services such as DHCP, DNS, and file sharing.
- Management: Restricted access for network administration.
- Voice: Dedicated network for IP telephones.
- Security/IoT: Restricted communication with approved monitoring and management systems.
- Printers: Accessible only by authorized departments and administrators.
- BYOD: Limited access to approved company resources.
- Guest: Internet access only; no internal network access.
- Contractors: Access limited to explicitly authorized resources.

ACLs or firewall policies will enforce these restrictions.

## 5. Implementation Status

- [x] Establish proposed VLAN structure.
- [x] Separate BYOD, Guest, and Contractor networks.
- [x] Define proposed wireless SSIDs.
- [x] Establish preliminary segmentation policies.
- [ ] Finalize VLAN subnet assignments.
- [ ] Configure VLANs and switch ports.
- [ ] Configure trunk links and inter-VLAN routing.
- [ ] Implement and test access control policies.

**Current Status:** VLAN design documented. Configuration and testing have not yet begun.