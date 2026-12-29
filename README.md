# Enterprise two-site networking lab

A Cisco Packet Tracer lab that simulates a company with two sites: a main office and a branch office. Each site follows a three-tier hierarchical design (access, distribution and core), and the two are connected through a single simulated ISP.

I built the lab in phases and tracked it with Git. That gave me clean backups and a change history, and it made it easy to document each stage as I went. Every phase has its own verification write-up, and I also kept a log of the things that broke and how I fixed them.

## Network topology

![Dual-site enterprise topology](images/Topology.png)

## What this lab covers

**Layer 2 design and security**

- Segmenting the network into different VLANs to create separated broadcast domains
- Hardening access ports with port security, BPDU Guard, and shutting down unused switchports (parked in a blackhole VLAN)
- Securing in-bound management of devices with the local database authentication method, access to priviledge-EXEC mode using an encrypted secret, and out-of-bound management with SSHv2 exclusively

**Redundancy and high availability**

- Per-VLAN root bridges with Rapid PVST+ for load balancing and fast convergence
- Layer 2 EtherChannel (LACP) between the distribution switches to remove single points of failure
- HSRP for first-hop gateway redundancy, with the active gateway for each VLAN matched to its respective STP root bridge so traffic doesn't take needless detours over the distribution links

**IP addressing and network services**

- A scalable addressing scheme using VLSM, with room left for growth
- DHCP, DNS, NTP and TFTP (for config backups), with the servers in the main office and the branch office reaching services across the GRE tunnel
- For practice, two different DHCP approaches on purpose: a dedicated DHCP server in the main office, and distribution switch DSW3 acting as the DHCP server for the branch office

**Routing and connectivity**

- Inter-VLAN routing through SVIs
- Single-area OSPF, extended between sites through a GRE tunnel between the core routers
- NAT (PAT) for internet access 
- ACLs to control out-of-bound management access, access to services (DNS, TFTP, HTTP/HTTPS, DHCP and NTP) and blocking Guests (VLAN60) from accessing business traffic

## Phases and documentation

| Phase | Topic                                                                           | Document                                                    |
| ----- | ------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1     | VLANs, trunks, access ports, port security, EtherChannel, STP                   | [Layer 2 verification](docs/verification-Layer2.md)         |
| 2     | IP addressing, inter-VLAN routing, HSRP, static and dynamic routing, GRE tunnel | [Layer 3 verification](docs/verification-Layer3.md)         |
| 3     | DHCP, DNS, NTP, TFTP                                                            | [IP services verification](docs/verification-IPServices.md) |
| 4     | NAT and ACLs                                                                    | [NAT and ACL verification](docs/verification-NAT-ACLs.md)   |
| -     | Faults I hit or injected on purpose, and how I fixed them                       | [Troubleshooting](docs/troubleshooting.md)                  |

Each verification document follows the same pattern: what I wanted to check, the commands I ran, what I expected to see, and the screenshots of the actual results.

## Design at a glance

**Main office (10.1.0.0/16)**

| VLAN | Name       | Subnet       |
| ---- | ---------- | ------------ |
| 10   | IT         | 10.1.10.0/24 |
| 20   | HR         | 10.1.20.0/24 |
| 30   | SERVERS    | 10.1.30.0/24 |
| 60   | GUESTS     | 10.1.60.0/24 |
| 77   | MANAGEMENT | 10.1.77.0/24 |

**Branch office (10.2.0.0/16)**

| VLAN | Name        | Subnet       |
| ---- | ----------- | ------------ |
| 40   | ENGINEERING | 10.2.40.0/24 |
| 50   | FINANCE     | 10.2.50.0/24 |
| 60   | GUESTS      | 10.2.60.0/24 |
| 77   | MANAGEMENT  | 10.2.77.0/24 |

Both sites also use VLAN 88 as the native VLAN and VLAN 99 (BLACKHOLE) for unused ports. Hosts get addresses starting from .20 in each subnet, which leaves the low addresses free for gateways and static devices.

**Key services**

- DHCP (main office): 10.1.30.10
- DHCP (branch office): 10.2.255.2
- DNS and NTP server (for both sites): 10.1.30.10
- HTTP/HTTPS (for both sites): 10.1.30.10
- TFTP server (for both sites): 10.1.30.11
- Internal names use `main.local` and `branch.local`

**Security policies**

- `ACCESS-TO-SERVERS` limits what devices can reach the server VLAN (management, IT and branch traffic, DNS, DHCP, HTTP/HTTPS, NTP and TFTP). I applied this ACL on SVI interface for VLAN30 **outbound** so to filter traffic that is routed towards VLAN30 devices.
- `GUESTS-ISOLATION` keeps guests away from every other internal VLAN at both sites while still allowing DHCP, DNS and internet access. I applied this ACL on SVI interface for VLAN60 **inbound** so to keep it as close to the source as possible, filtering traffic originating from VLAN60.
- `SSH-MANAGEMENT-ONLY` restricts SSHv2 access to the management VLAN. I applied this ACL **inbound** on all vty lines for each access, distribution and core networking node to provide secure remote management.

## Lab credentials

This is a lab environment, so every device uses the same simple credentials prioritising ease of use over real security best practices.

| Access method                   | Username | Password |
| ------------------------------- | -------- | -------- |
| Console / VTY lines / SSH       | admin    | `ccnp`   |
| Console / VTY lines / SSH       | user1    | `ccna`   |
| Privileged EXEC (enable secret) | N/A      | `cisco`  |

SSH access is restricted by the `SSH-MANAGEMENT-ONLY` ACL, so connect from a device in the management VLAN (77).

## IP addressing

### ISP

| Device    | Interface | IP Address    | Subnet Mask     | Gateway |
| --------- | :-------: | ------------- | --------------- | :-----: |
| ISPRouter |  s0/1/0   | 203.0.113.1   | 255.255.255.252 |   N/A   |
| ISPRouter |  s0/1/1   | 203.0.113.5   | 255.255.255.252 |   N/A   |
| ISPRouter | loopback0 | 203.0.113.100 | 255.255.255.255 |   N/A   |

### Main office

| Device   | Interface | IP Address  | Subnet Mask     | Gateway   |
| -------- | --------- | ----------- | --------------- | --------- |
| CR1      | s0/1/0    | 203.0.113.2 | 255.255.255.252 | N/A       |
| CR1      | g0/0/0    | 10.1.250.1  | 255.255.255.252 | N/A       |
| CR1      | g0/0/1    | 10.1.250.5  | 255.255.255.252 | N/A       |
| CR1      | loopback0 | 10.1.255.1  | 255.255.255.255 | N/A       |
| CR1      | tunnel0   | 172.16.0.1  | 255.255.255.252 | N/A       |
| HSRP VIP | VLAN10    | 10.1.10.1   | 255.255.255.0   | N/A       |
| HSRP VIP | VLAN20    | 10.1.20.1   | 255.255.255.0   | N/A       |
| HSRP VIP | VLAN30    | 10.1.30.1   | 255.255.255.0   | N/A       |
| HSRP VIP | VLAN60    | 10.1.60.1   | 255.255.255.0   | N/A       |
| HSRP VIP | VLAN77    | 10.1.77.1   | 255.255.255.0   | N/A       |
| DSW1     | g0/1      | 10.1.250.2  | 255.255.255.252 | N/A       |
| DSW1     | VLAN10    | 10.1.10.2   | 255.255.255.0   | N/A       |
| DSW1     | VLAN20    | 10.1.20.2   | 255.255.255.0   | N/A       |
| DSW1     | VLAN30    | 10.1.30.2   | 255.255.255.0   | N/A       |
| DSW1     | VLAN60    | 10.1.60.2   | 255.255.255.0   | N/A       |
| DSW1     | VLAN77    | 10.1.77.2   | 255.255.255.0   | N/A       |
| DSW1     | loopback0 | 10.1.255.2  | 255.255.255.255 | N/A       |
| DSW2     | g0/2      | 10.1.250.6  | 255.255.255.252 | N/A       |
| DSW2     | VLAN10    | 10.1.10.3   | 255.255.255.0   | N/A       |
| DSW2     | VLAN20    | 10.1.20.3   | 255.255.255.0   | N/A       |
| DSW2     | VLAN30    | 10.1.30.3   | 255.255.255.0   | N/A       |
| DSW2     | VLAN60    | 10.1.60.3   | 255.255.255.0   | N/A       |
| DSW2     | VLAN77    | 10.1.77.3   | 255.255.255.0   | N/A       |
| DSW2     | loopback0 | 10.1.255.3  | 255.255.255.255 | N/A       |
| ASW1     | VLAN77    | 10.1.77.4   | 255.255.255.0   | 10.1.77.1 |
| ASW2     | VLAN77    | 10.1.77.5   | 255.255.255.0   | 10.1.77.1 |

### Branch office

| Device   | Interface | IP Address  | Subnet Mask     | Gateway   |
| -------- | --------- | ----------- | --------------- | --------- |
| CR2      | s0/1/1    | 203.0.113.6 | 255.255.255.252 | N/A       |
| CR2      | g0/0/0    | 10.2.250.1  | 255.255.255.252 | N/A       |
| CR2      | g0/0/1    | 10.2.250.5  | 255.255.255.252 | N/A       |
| CR2      | loopback0 | 10.2.255.1  | 255.255.255.255 | N/A       |
| CR2      | tunnel0   | 172.16.0.2  | 255.255.255.252 | N/A       |
| HSRP VIP | VLAN40    | 10.2.40.1   | 255.255.255.0   | N/A       |
| HSRP VIP | VLAN50    | 10.2.50.1   | 255.255.255.0   | N/A       |
| HSRP VIP | VLAN60    | 10.2.60.1   | 255.255.255.0   | N/A       |
| HSRP VIP | VLAN77    | 10.2.77.1   | 255.255.255.0   | N/A       |
| DSW3     | g0/1      | 10.2.250.2  | 255.255.255.252 | N/A       |
| DSW3     | VLAN40    | 10.2.40.2   | 255.255.255.0   | N/A       |
| DSW3     | VLAN50    | 10.2.50.2   | 255.255.255.0   | N/A       |
| DSW3     | VLAN60    | 10.2.60.2   | 255.255.255.0   | N/A       |
| DSW3     | VLAN77    | 10.2.77.2   | 255.255.255.0   | N/A       |
| DSW3     | loopback0 | 10.2.255.2  | 255.255.255.255 | N/A       |
| DSW4     | g0/2      | 10.2.250.6  | 255.255.255.252 | N/A       |
| DSW4     | VLAN40    | 10.2.40.3   | 255.255.255.0   | N/A       |
| DSW4     | VLAN50    | 10.2.50.3   | 255.255.255.0   | N/A       |
| DSW4     | VLAN60    | 10.2.60.3   | 255.255.255.0   | N/A       |
| DSW4     | VLAN77    | 10.2.77.3   | 255.255.255.0   | N/A       |
| DSW4     | loopback0 | 10.2.255.3  | 255.255.255.255 | N/A       |
| ASW3     | VLAN77    | 10.2.77.4   | 255.255.255.0   | 10.2.77.1 |
| ASW4     | VLAN77    | 10.2.77.5   | 255.255.255.0   | 10.2.77.1 |

## What I learned from breaking it

The troubleshooting section covers three encountered issues, one of which I injected on purpose to see how the network would behave. The main lessons:

- **ACLs and TFTP:** TFTP starts on UDP 69 but moves the data over higher ports, so an ACL that only permits port 69 lets the first packet through and drops the rest.
- **ACLs and device-sourced traffic:** a router's own traffic (CR2's NTP) used the tunnel address as its source, not a local interface address, so it needs its own permit entry.
- **HSRP and DHCP:** While HSRP provides IP gateway and MAC redundancy, it doesn't synchronise configuration between switches, therefore, I deliberately left `ip helper-address` off DSW2. When I caused DSW1 to fail, new clients requiring IP addressing via DHCP would not obtain a valid address. Redundancy requires more than redundant hardware and network paths. It also depends on consistent configuration, correct protocol operation, and ensuring that all services and supporting functions remain available during a failover.

## Tools

- Cisco Packet Tracer 8.2.2.0400
- Git for version control

## Repository layout

```
.
├── README.md
├── configs/
│   ├── branch-office/
│   │   └── ASW3, ASW4, DSW3, DSW4, CR2 configs.txt
│   ├── ISP/
│   │   └── ISP config.txt
│   └── main-office/
│       └── ASW1, ASW2, DSW1, DSW2, CR1 configs.txt
├── docs/
│   ├── verification-Layer2.md
│   ├── verification-Layer3.md
│   ├── verification-IPServices.md
│   ├── verification-NAT-ACLs.md
│   └── troubleshooting.md
├── images/
│   ├── IPServices/       (verification screenshots)
│   ├── Layer2/           (verification screenshots)
│   ├── Layer3/           (verification screenshots)
│   ├── NATandACLs/       (verification screenshots)
│   ├── Troubleshooting/  (verification screenshots)
│   └── topology.png
└── dual-site-enterprise-lab.pkt
```
