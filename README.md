# Northstar Engineering & Industrial Solutions

## Enterprise Network Design and Implementation

**Project Status:** In Progress
**Lab Environment:** Cisco Modeling Labs (CML) 2.11
**Address Space:** `172.16.0.0/23`

## About This Project

Northstar Engineering & Industrial Solutions is a fictional company created as the foundation for an enterprise networking design and implementation project.

I already have my CCNA certification, and this project is an opportunity to strengthen my networking knowledge by designing, building, configuring, and troubleshooting an enterprise network from the ground up.

I'm taking the role of the network engineer responsible for the company's network infrastructure, documenting the design decisions and understanding why the technologies are used.

The goal is to develop practical skills beyond prebuilt labs and build a network that demonstrates enterprise networking concepts.

## Company Overview

Northstar has 50 employees across four departments.

| Department | Employees |
|---|---:|
| Engineering | 20 |
| IT | 8 |
| Operations | 15 |
| Human Resources | 7 |
| **Total** | **50** |

## Network Overview

The proposed network consists of:

- One edge router (R1).
- Two distribution switches (DSW1 and DSW2).
- Two access switches (ASW1 and ASW2).
- One consolidated Ubuntu server.
- Eight wireless access points.
- Four wireless networks for corporate, BYOD, guest, and contractor access.

The design includes VLAN segmentation, Layer 3 switching, inter-VLAN routing, HSRP gateway redundancy, and LACP EtherChannel between the distribution switches.

HSRP and LACP functionality will be verified using the selected CML device images before implementation is considered complete.

VLAN 70 is reserved for future use. Voice and video communications will run through employee laptops; dedicated desk phones are not part of the current design.

## Server Infrastructure

One Ubuntu Server 24.04.5 LTS node represents the centralized enterprise services environment.

**Hostname:** `NORTHSTAR-SRV01`
**VLAN:** 50 — SERVERS
**IP Address:** `172.16.1.153/30`
**Default Gateway:** `172.16.1.154`

Planned services include DHCP, DNS, Samba file sharing, and TACACS+.

The consolidated lab server does not imply that a production enterprise would necessarily host all services on one physical server.

## Tools

- Cisco Modeling Labs (CML)
- Cisco IOSv and IOSvL2
- Cisco IOL Layer 2
- Ubuntu Server
- Git and GitHub
- Visual Studio Code
- Microsoft Word and Excel
- diagrams.net

## Project Documentation

| Document | Purpose |
|---|---|
| [Network Design and Implementation Plan](documentation/network-design-and-implementation-plan.md) | Overall architecture and implementation approach |
| [VLAN Design](documentation/vlan-design.md) | VLAN assignments, wireless networks, and segmentation |
| [IPv4 Address Space Allocation](documentation/ipv4-address-space-allocation.md) | Subnetting and IP address assignments |
| [Server Infrastructure](documentation/server-infrastructure.md) | Server configuration and planned services |
| [Project Roadmap](documentation/project-roadmap.md) | Project phases and progress |

Detailed IP assignments and interface connections are maintained in the accompanying Excel workbook and network topology diagram.

## Current Project Status

The initial CML topology has been established. Company requirements, VLAN assignments, subnet allocations, gateway assignments, and the overall network design have been documented.

**Current Focus:** Finalize documentation, verify device image capabilities, and prepare for network implementation.

## Project Goal

This is an ongoing learning and portfolio project. Design decisions, configurations, troubleshooting, and testing results will be documented throughout implementation.

The objective is to build a functional enterprise network while developing the practical knowledge and problem-solving skills expected of a network engineer.