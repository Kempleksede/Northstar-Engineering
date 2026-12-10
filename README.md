# Northstar Engineering & Industrial Solutions

## Enterprise Network Design and Implementation

**Project Status:** In Progress  
**Environment:** Cisco Modeling Labs (CML)  
**Address Space:** `172.16.0.0/23`

---

## About This Project

Northstar Engineering & Industrial Solutions is a fictional company created as the foundation for an enterprise networking design and implementation project.

I already have my CCNA certification, and one of my goals is to strengthen my networking knowledge by moving beyond prebuilt labs and designing an enterprise network from the ground up.

For this project, I'm taking the role of the network engineer responsible for planning, designing, implementing, testing, and documenting the company's network infrastructure.

Rather than starting with a completed topology or following someone else's configuration, I'm working through the decisions involved in building a network and understanding why those decisions are made.

My goal is not simply to build a working network, but to understand how the different technologies work together in a real-world environment.

## Company Overview

Northstar is a fictional engineering and industrial solutions company with approximately 50 employees across four departments.

| Department | Employees |
|---|---:|
| Engineering | 20 |
| IT | 8 |
| Operations | 15 |
| Human Resources | 7 |
| **Total** | **50** |

The preliminary network inventory estimates approximately 268 network-connected devices, including computers, mobile devices, IP phones, printers, cameras, access-control equipment, infrastructure devices, and engineering equipment.

These figures are planning estimates and will be refined as the network design progresses.

## Network Design Overview

The network is being designed to provide departmental separation, centralized services, secure communication, and room for future growth.

### VLANs and Network Segmentation

The proposed design includes 12 VLANs:

| VLAN | Name | Purpose |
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
| 100 | BYOD | Personal employee devices |
| 110 | GUEST | Visitor access |
| 120 | CONTRACTORS | Authorized contractor access |

Inter-VLAN communication will be controlled through routing policies and access control lists (ACLs).

### Wireless Network Design

Four wireless SSIDs are proposed:

- **Northstar-Corporate:** Company-managed devices.
- **Northstar-BYOD:** Personal employee devices.
- **Northstar-Guest:** Visitor internet access.
- **Northstar-Contractor:** Authorized contractor access.

The corporate wireless network may use 802.1X authentication and RADIUS with dynamic VLAN assignment.

### IPv4 Addressing

The selected private IPv4 allocation is:

`172.16.0.0/23`

This provides 512 total addresses within the parent allocation. The block will be subdivided using Variable Length Subnet Masking (VLSM) to accommodate the proposed VLANs.

Individual subnet assignments, default gateways, DHCP scopes, and reserved addresses will be finalized during the detailed addressing phase.

### Routing and Switching

The proposed network technologies include:

- Layer 2 switching and VLAN trunking.
- Layer 3 switching and inter-VLAN routing.
- LACP EtherChannel for link aggregation.
- OSPF for dynamic routing.
- VRRP for gateway redundancy.
- ACLs for network access control.

These technologies will be evaluated and implemented as the topology and requirements are finalized.

## Server Infrastructure

The project will use one Ubuntu Server 24.04.5 LTS node in CML to represent centralized enterprise services.

**Proposed hostname:** `NORTHSTAR-SRV01`  
**Proposed VLAN:** 50 - SERVERS

Planned services include:

| Service | Purpose |
|---|---|
| DHCP | Automatic IP address assignment |
| DNS | Internal hostname and domain resolution |
| Samba (SMB) | Departmental and shared file storage |
| TACACS+ | Centralized network device authentication and authorization |

The single CML server represents consolidated lab services and does not imply that a production enterprise would necessarily operate all services on one physical server.

## Tools and Technologies

The project uses the following tools and technologies:

- Cisco Modeling Labs (CML)
- Cisco IOSv routers and Layer 3 switches
- Cisco IOL Layer 2 switches
- Ubuntu Server
- Git and GitHub
- Visual Studio Code
- Microsoft Word and Excel
- diagrams.net (draw.io)

## Project Documentation

Technical decisions, design information, and project progress are documented separately.

| Document | Description |
|---|---|
| [IPv4 Address Space Allocation](documentation/ipv4-address-space-allocation.md) | Address allocation, company size, and preliminary device estimates |
| [VLAN Design](documentation/vlan-design.md) | VLAN assignments, wireless networks, and segmentation policies |
| [Server Infrastructure](documentation/server-infrastructure.md) | Ubuntu Server platform and planned enterprise services |
| [Project Roadmap](documentation/project-roadmap.md) | Project milestones, implementation tasks, and progress |

## Project Roadmap

The project is organized into five major phases:

1. **Planning and Requirements:** Establish business requirements, company size, tools, and project structure.
2. **Network Design:** Develop VLANs, IP addressing, device requirements, topology, and routing design.
3. **Network Implementation:** Build and configure the network in CML.
4. **Testing and Verification:** Validate connectivity, routing, redundancy, services, and security.
5. **Final Documentation and Portfolio:** Document configurations, testing results, diagrams, and lessons learned.

See the [Project Roadmap](documentation/project-roadmap.md) for detailed progress.

## Current Project Status

The initial CML topology has been established, and the foundational project documentation is in place.

Completed work includes:

- Established the fictional company and departmental requirements.
- Created the GitHub repository and project structure.
- Selected the private IPv4 address allocation.
- Developed the proposed VLAN and wireless network design.
- Established the preliminary device inventory.
- Selected Ubuntu Server as the centralized lab server platform.
- Documented the proposed enterprise services.

**Current Focus:** Complete device requirements, VLSM subnet assignments, IP addressing, and final topology design before beginning device configuration.

---

## Project Philosophy

This project is intended to be an ongoing learning experience rather than simply a finished network configuration.

Design decisions, configuration changes, troubleshooting, and testing results will be documented throughout the process.

The objective is to build a functional enterprise network while developing the practical knowledge and problem-solving skills required of a network engineer.