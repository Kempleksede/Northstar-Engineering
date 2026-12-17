# Northstar Engineering & Industrial Solutions

## Enterprise Network Design and Implementation Plan

**Project Status:** Layer 2 Implementation Complete; Layer 3 Implementation Pending.
**Lab Environment:** Cisco Modeling Labs (CML) 2.11

## 1. Project Overview

This project designs and implements an enterprise network for Northstar Engineering & Industrial Solutions, a fictional company with 50 employees across four departments.

The network will provide departmental connectivity, centralized services, wireless access, network management, and controlled communication between network segments.

## 2. Network Topology

The CML topology consists of:

| Device | Quantity | Role |
|---|---:|---|
| R1 | 1 | Edge router |
| DSW1 / DSW2 | 2 | Distribution and Layer 3 switching |
| ASW1 / ASW2 | 2 | Layer 2 access switching |
| Ubuntu Server | 1 | Centralized enterprise services |

R1 connects to both distribution switches using separate routed links. The distribution switches are interconnected through a two-link Layer 2 LACP EtherChannel.

Each access switch has redundant trunk uplinks to both distribution switches. Rapid PVST+ manages redundant Layer 2 paths. DSW1 is configured as the primary root bridge and DSW2 as the secondary root bridge for the planned VLANs. Normal STP operation and redundant uplink roles have been verified on both access switches.

The Ubuntu server connects directly to DSW1.

A single CML AP node serves as a logical placeholder for the eight planned physical wireless access points (APs 1–8). The eight physical APs are not individually emulated due to CML node limitations.

## 3. Routing and Gateway Redundancy

The distribution switches will provide inter-VLAN routing.

HSRP is planned for VLANs 10, 20, 30, 40, 60, 80, 100, 110, and 120. The virtual gateway address follows the last-usable-address convention for each subnet.

VLANs 50 (SERVERS) and 90 (PRINTERS) will use single gateways hosted on DSW1.

R1 provides the connection toward the external network.

LACP has been configured and verified between DSW1 and DSW2.

HSRP compatibility and operation remain to be validated before implementation.

## 4. VLAN and Wireless Design

The network uses 12 primary VLAN assignments and one dedicated native VLAN:

| VLAN | Name | Purpose |
|---:|---|---|
| 10 | ENGINEERING | Engineering department |
| 20 | IT | IT department |
| 30 | OPERATIONS | Operations department |
| 40 | HR | Human Resources |
| 50 | SERVERS | Centralized services |
| 60 | MANAGEMENT | Network device management |
| 70 | VOICE | Reserved; currently unused |
| 80 | SECURITY-IOT | Cameras and access control |
| 90 | PRINTERS | Network printers |
| 100 | BYOD | Personal employee devices |
| 110 | GUEST | Visitor access |
| 120 | CONTRACTORS | Authorized contractor access |
| 999 | NATIVE | Dedicated native VLAN for switch trunk links |

Wireless SSIDs:

- Northstar-Corporate
- Northstar-BYOD
- Northstar-Guest
- Northstar-Contractor

Employees use their laptops for Teams voice and video. Dedicated desk phones and a separate voice network are not included in the current design.

Detailed VLAN assignments and segmentation objectives are documented in `vlan-design.md`.

## 5. IPv4 Addressing

The network uses the private address block `172.16.0.0/23`.

VLSM allocations have been completed for the planned VLANs and routed connections.

The design uses the last usable address in each HSRP-enabled subnet as its virtual default gateway. VLANs 50 and 90 use single gateways on DSW1.

The management subnet provides addresses for 12 physical infrastructure devices: ASW1, ASW2, eight wireless access points, and DSW1 and DSW2. It also includes one HSRP virtual IP. R1 is managed through its routed interfaces and does not use VLAN 60.

Two `/30` networks provide the routed connections between R1 and the distribution switches.

Detailed subnet calculations, interface addresses, and gateway assignments are maintained in the IP addressing documentation and Excel workbook.

## 6. Endpoint and Infrastructure Inventory

The current planning inventory includes:

| Category | Quantity |
|---|---:|
| Employee laptops | 50 |
| Company-assigned IT cell phones | 8 |
| Personal BYOD devices | 50 |
| Network printers | 4 |
| Security and IoT devices | 30 |
| Network infrastructure devices | 13 |
| Consolidated Ubuntu server | 1 |

The eight IT cell phones are assigned to VLAN 20 along with the eight IT laptops.

The infrastructure count includes R1, both distribution switches, both access switches, and eight wireless access points. R1 is managed through its routed interfaces rather than VLAN 60.

## 7. Server Infrastructure

One Ubuntu Server 24.04.5 LTS node represents centralized enterprise services.

| Setting | Assignment |
|---|---|
| Hostname | NORTHSTAR-SRV01 |
| VLAN | 50 — SERVERS |
| IP address | 172.16.1.153/30 |
| Default gateway | 172.16.1.154 |
| Connection | DSW1 G0/3 |
| Network interfaces | 1 |

Planned services include DHCP, DNS, Samba file sharing, and TACACS+.

DHCP relay will be configured on the appropriate Layer 3 VLAN interfaces to reach the centralized server.

Further server details are documented in `server-infrastructure.md`.

## 8. Network Segmentation Objectives

The network design establishes the following access requirements:

- Departmental networks remain logically separated.
- Network management access is restricted to authorized IT administrators.
- Security and IoT devices have access limited to their monitoring and management requirements.
- Printers are accessible only to authorized networks and users.
- BYOD devices remain separate from company-managed devices.
- Guest access is limited to internet connectivity.
- Contractors receive access only to authorized resources.

The specific access-control implementation will be determined during configuration.

## 9. Implementation Plan

Implementation follows this sequence:

- [x] Build and verify the CML topology.
- [x] Configure device hostnames.
- [x] Create VLANs on all four switches.
- [x] Configure department access ports.
- [x] Configure and verify access-to-distribution trunk links.
- [x] Configure and verify the AP uplink trunk.
- [x] Establish and verify the distribution switch LACP EtherChannel.
- [x] Configure and verify the EtherChannel trunk.
- [x] Rapid PVST+ enabled on all four switches.
- [x] Configure DSW1 as root primary and DSW2 as root secondary.
- [x] Verify redundant uplink roles on ASW1 and ASW2.
- [x] Enable Loop Guard globally on all four switches.
- [x] Enable BPDU Guard on department endpoint access ports.
- [ ] Configure Layer 3 interfaces, inter-VLAN routing, and HSRP.
- [ ] Configure R1 and external connectivity.
- [ ] Configure Ubuntu server networking and planned services.
- [ ] Configure DHCP relay and network access controls.
- [ ] Test connectivity, redundancy, routing, and services.
- [ ] Document configurations and verification results.

## 10. Project Status

The network topology, VLAN design, IP addressing plan, and overall architecture have been established.

Initial Layer 2 implementation is complete. This includes VLAN creation, access port assignments, trunk configuration, the distribution switch LACP EtherChannel, and Rapid PVST+.

Normal STP operation has been verified, including root bridge selection and redundant uplink roles. Loop Guard and BPDU Guard are configured.

Layer 3 routing, HSRP, external connectivity, server services, network access controls, and functional testing remain pending.
