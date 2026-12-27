# Northstar Engineering & Industrial Solutions

## IPv4 Address Space Allocation

**Document Version:** 1.3
**Project Status:** Address Planning Complete; Implementation Pending

## 1. Parent Address Allocation

The network uses the private IPv4 address block `172.16.0.0/23`.

| Property | Value |
|---|---|
| Network | 172.16.0.0 |
| Prefix | /23 |
| Subnet Mask | 255.255.254.0 |
| Total Addresses | 512 |
| Usable Addresses in Parent Block | 510 |
| First Address | 172.16.0.0 |
| Last Address | 172.16.1.255 |
| Broadcast Address | 172.16.1.255 |

Variable Length Subnet Masking (VLSM) is used to allocate appropriately sized subnets to each VLAN and routed connection.

## 2. VLAN Subnet Allocations

| VLAN | Name | Planned Devices | Prefix | Network | Usable Host Range | Broadcast |
|---:|---|---:|---:|---|---|---|
| 100 | BYOD | 50 | /26 | 172.16.0.0 | .1–.62 | .63 |
| 110 | GUEST | 50 | /26 | 172.16.0.64 | .65–.126 | .127 |
| 120 | CONTRACTORS | 50 | /26 | 172.16.0.128 | .129–.190 | .191 |
| 80 | SECURITY-IOT | 30 | /26 | 172.16.0.192 | .193–.254 | .255 |
| 10 | ENGINEERING | 20 | /27 | 172.16.1.0 | .1–.30 | .31 |
| 30 | OPERATIONS | 15 | /27 | 172.16.1.32 | .33–.62 | .63 |
| 20 | IT | 16 | /27 | 172.16.1.64 | .65–.94 | .95 |
| 60 | MANAGEMENT | 12 | /27 | 172.16.1.96 | .97–.126 | .127 |
| 40 | HR | 7 | /28 | 172.16.1.128 | .129–.142 | .143 |
| 90 | PRINTERS | 4 | /29 | 172.16.1.144 | .145–.150 | .151 |
| 50 | SERVERS | 1 | /29 | 172.16.1.152 | .153–.158 | .159 |
| 70 | VOICE | 0 | Unassigned | — | — | — |

All abbreviated host ranges in the table refer to the third octet and `172.16.1.x` or `172.16.0.x`, as indicated by the network column.

The management subnet has 12 physical device management addresses: two distribution switches, two access switches, and eight wireless access points. One additional address is reserved for the VRRP virtual IP, bringing the total assigned addresses to 13. R1 is managed through its routed interfaces and does not use VLAN 60.

## 3. Routed Point-to-Point Links

Two `/30` networks connect R1 to the distribution switches.

| Connection | Network | Device Interface | IP Address |
|---|---|---|---|
| R1–DSW1 | 172.16.1.160/30 | R1 G0/0 | 172.16.1.161 |
| R1–DSW1 | 172.16.1.160/30 | DSW1 G0/0 | 172.16.1.162 |
| R1–DSW2 | 172.16.1.164/30 | R1 G0/1 | 172.16.1.165 |
| R1–DSW2 | 172.16.1.164/30 | DSW2 G0/0 | 172.16.1.166 |

The DSW1–DSW2 EtherChannel uses Layer 2 links and does not require a separate routed subnet.

## 4. Gateway Assignments

The last usable address in each VRRP-enabled subnet is reserved for its virtual default gateway.

| VLAN | Name | Default Gateway / VRRP VIP |
|---:|---|---|
| 10 | ENGINEERING | 172.16.1.30 |
| 20 | IT | 172.16.1.94 |
| 30 | OPERATIONS | 172.16.1.62 |
| 40 | HR | 172.16.1.142 |
| 60 | MANAGEMENT | 172.16.1.126 |
| 80 | SECURITY-IOT | 172.16.0.254 |
| 100 | BYOD | 172.16.0.62 |
| 110 | GUEST | 172.16.0.126 |
| 120 | CONTRACTORS | 172.16.0.190 |

VLANs 50 and 90 use single gateways on DSW1:

| VLAN | Name | Default Gateway |
|---:|---|---|
| 50 | SERVERS | 172.16.1.158 |
| 90 | PRINTERS | 172.16.1.150 |

The detailed physical SVI assignments and device interface addresses are maintained in the IP addressing workbook.

VRRP is planned and will be verified against the selected CML images before implementation.

## 5. Address Space Summary

| Allocation | Addresses |
|---|---:|
| VLAN subnets | 416 |
| Routed point-to-point links | 8 |
| **Total Allocated** | **424** |
| **Remaining** | **88** |

The remaining contiguous address range is:

`172.16.1.168–172.16.1.255`

## 6. Implementation Status

- [x] Parent address block selected.
- [x] VLSM subnet allocations completed.
- [x] Gateway assignments established.
- [x] Routed point-to-point links allocated.
- [x] Configured and verified routed connectivity between R1 and both distribution switches.
- [x] Remaining address space identified.
- [ ] Configure VLAN gateway interfaces and VRRP.
- [ ] Configure DHCP scopes and relay.
- [ ] Verify connectivity and routing.

**Current Status:** Address planning complete. Device configuration and testing remain pending.