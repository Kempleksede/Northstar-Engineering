# Northstar Engineering & Industrial Solutions
## Server Infrastructure

**Project:** Enterprise Network Design and Implementation  
**Status:** Proposed Design  
**Version:** 1.1  
**Last Updated:** December 2026

## 1. Server Platform

Northstar will use one Ubuntu Server node in the Cisco Modeling Labs (CML) environment to represent centralized enterprise services.

| Property | Selection |
|---|---|
| Operating System | Ubuntu Server 24.04.5 LTS |
| Proposed Hostname | NORTHSTAR-SRV01 |
| Proposed VLAN | 50 - SERVERS |
| Server Count in CML | 1 |

The single CML node represents consolidated services for the lab. It does not imply that a production company would necessarily operate all services on one physical server.

## 2. Planned Network Services

| Service | Purpose |
|---|---|
| DHCP | Automatically assigns IP addresses to client devices |
| DNS | Resolves internal hostnames and domain names |
| Samba (SMB) | Provides shared folders and file access |
| TACACS+ | Centralizes authentication and authorization for network device administration |

DHCP will provide address scopes for the client VLANs. Layer 3 interfaces will relay DHCP requests to the server where required.

Samba will provide department-specific and shared file storage with appropriate access permissions.

TACACS+ will provide centralized administrative authentication for supported network devices. Local emergency administrator accounts will remain available.

## 3. Server Network and Security

The server will reside in VLAN 50.

The final IP addressing plan will define its static IP address, default gateway, and DNS configuration.

Access to server services will be restricted through ACLs or firewall policies. Only required devices and networks will be permitted to communicate with each service.

Administrative access will be restricted to authorized IT personnel.

## 4. Implementation Plan

- [x] Select Ubuntu Server 24.04.5 LTS.
- [x] Establish one centralized CML server node.
- [ ] Configure hostname and static IP address.
- [ ] Configure VLAN 50 connectivity.
- [ ] Install and configure DHCP.
- [ ] Install and configure DNS.
- [ ] Configure Samba file sharing and permissions.
- [ ] Evaluate and configure TACACS+.
- [ ] Test services and access restrictions.

**Current Status:** Server platform selected. Enterprise services have not yet been installed or configured.