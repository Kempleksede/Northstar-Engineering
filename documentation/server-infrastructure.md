# Northstar Engineering & Industrial Solutions

## Server Infrastructure

**Document Version:** 1.2
**Project Status:** Design Complete; Implementation Pending

## 1. Overview

The network uses one Ubuntu Server node in CML to represent centralized enterprise services.

This consolidated lab server provides a practical environment for implementing and testing the planned services without requiring multiple server nodes.

## 2. Server Configuration

| Setting | Assignment |
|---|---|
| Hostname | NORTHSTAR-SRV01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| CML Nodes | 1 |
| VLAN | 50 — SERVERS |
| IP Address | 172.16.1.153/30 |
| Default Gateway | 172.16.1.154 |
| Connected Device | DSW1 |
| Switch Interface | G0/3 |
| Network Interfaces | 1 |

The server uses a static IP address within the VLAN 50 subnet.

## 3. Planned Services

| Service | Purpose |
|---|---|
| DHCP | Automatic IP address assignment |
| DNS | Internal hostname and domain resolution |
| Samba (SMB) | Departmental and shared file storage |
| TACACS+ | Centralized network device authentication and authorization |

These services will be configured and tested during implementation.

## 4. Network Integration

The server connects directly to DSW1 through interface G0/3.

DHCP relay will be configured on the appropriate Layer 3 VLAN interfaces to forward client requests to the server.

Access to server services will be limited according to the network's segmentation and access requirements.

## 5. Implementation Status

- [x] Ubuntu Server platform selected.
- [x] Server hostname established.
- [x] VLAN and IP addressing assigned.
- [x] CML connection identified.
- [ ] Install and configure Ubuntu Server.
- [ ] Configure static network addressing.
- [ ] Configure DHCP and DNS.
- [ ] Configure Samba file sharing.
- [ ] Configure TACACS+.
- [ ] Test service availability and network access.

**Current Status:** Server design complete. Installation, configuration, and testing remain pending.

The consolidated CML server represents lab services and does not imply that a production enterprise would necessarily host all services on one physical server.