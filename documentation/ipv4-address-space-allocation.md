# Northstar Engineering & Industrial Solutions
## IPv4 Address Space Allocation

**Project:** Enterprise Network Design and Implementation  
**Status:** Proposed Design  
**Version:** 1.2  
**Last Updated:** December 2026

## 1. Address Allocation

The selected private IPv4 address block for the Northstar network is:

| Property | Allocation |
|---|---|
| Network | `172.16.0.0/23` |
| Subnet Mask | `255.255.254.0` |
| Total Addresses | 512 |
| Usable Addresses (single subnet) | 510 |
| Address Range | `172.16.0.0 – 172.16.1.255` |
| Broadcast Address (single subnet) | `172.16.1.255` |

The `/23` allocation provides sufficient address space for the current estimated network and reasonable future growth.

The block will be divided into smaller subnets using VLSM to support the proposed VLAN structure.

## 2. Company and Device Estimates

Northstar currently has an estimated workforce of 50 employees.

| Department | Employees |
|---|---:|
| Engineering | 20 |
| IT | 8 |
| Operations | 15 |
| Human Resources | 7 |
| **Total** | **50** |

Preliminary network-connected device estimate:

| Device Category | Estimated Quantity |
|---|---:|
| Computers and laptops | 50 |
| Mobile devices | 50 |
| IP phones | 50 |
| Printers | 4 |
| IP cameras | 20 |
| Badge readers/access controllers | 10 |
| Wireless access points | 8 |
| Network infrastructure devices | 15 |
| Centralized CML server node | 1 |
| Engineering equipment | 30 |
| Other IoT devices | 30 |
| **Estimated Total** | **268** |

These figures are planning estimates, not finalized simultaneous IP address requirements. Actual subnet sizes will be determined after device counts and VLAN assignments are reviewed.

## 3. Subnetting Strategy

The `/23` block will be divided among the proposed 12 VLANs using Variable Length Subnet Masking (VLSM).

Subnet sizes will be based on:
- Expected devices in each VLAN.
- Required network and broadcast addresses.
- Gateway and infrastructure address reservations.
- Allowance for future growth.

The detailed subnet assignments, gateway addresses, DHCP ranges, and reserved addresses will be documented in the final IP addressing plan.

## 4. Implementation Status

- [x] Select private IPv4 address allocation.
- [x] Establish preliminary device inventory.
- [ ] Calculate VLSM subnet assignments.
- [ ] Assign VLAN gateway addresses.
- [ ] Define DHCP scopes and reserved addresses.
- [ ] Configure and test addressing in CML.

**Current Status:** The overall address block is selected. Individual VLAN subnets have not yet been finalized or configured.