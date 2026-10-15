# Enterprise Two-sites networking lab

A Cisco Packet Tracer networking lab simulating a two-sites network topology: a main office and a branch office, each built on a three-tier hierarchical design (access, distribution and core) and connected through a single ISP.

The project is version-controlled with Git as a way to practice change tracking, keep clean backups, and help documenting the build-up phase by phase.

## Network Topology

![Dual-site enterprise topology](images/topology.png)

## Objectives

Layer 2 design and security

- Segment the network into VLANs and configure 802.1Q trunk links to isolate traffic between departments
- Harden access ports (port security, disabling unused ports, BPDU Guard) to prevent unauthorised access
- Secure device management with encrypted passwords and SSH instead of Telnet 

Redundancy and high availability

- Apply load balancing and fast convergence by configuring per-VLAN root bridges with Rapid PVST+
- Eliminate single points of failure at the distribution layer using Layer 2 EtherChannel
- Implement HSRP for first-hop gateway redundancy, aligning active routers with per-VLAN STP root bridges to ensure bandwidth conservation on the distribution uplinks 
 
IP addressing and network services

- Design a scalable IP addressing scheme using VLSM, with room reserved for future growth
- Automate host addressing with DHCP and back up device configurations to a TFTP server

Routing and connectivity

- Enable inter-VLAN routing through SVIs and dynamic routing using OSPF
- Connecting the two sites over a GRE tunnel between the core routers, extending OSPF adjacency across the ISP
- Control and translate traffic with ACLs and NAT to restrict access and provide internet connectivity

## IP addressing

### ISP

| Device    | Interface | IP Address    | Subnet Mask     | Gateway |
|-----------|:---------:|---------------|-----------------|:-------:|
| ISPRouter | s0/1/0    | 203.0.113.1   | 255.255.255.252 | N/A     |
| ISPRouter | s0/1/1    | 203.0.113.5   | 255.255.255.252 | N/A     |
| ISPRouter | loopback0 | 203.0.113.100 | 255.255.255.255 | N/A     |


### Main Office

| Device   | Interface | IP Address  | Subnet Mask     | Gateway   |
|----------|-----------|-------------|-----------------|-----------|
| CR1      | s0/1/0    | 203.0.113.2 | 255.255.255.252 | N/A       |
| CR1      | g0/0/0    | 10.1.250.1  | 255.255.255.252 | N/A       |
| CR1      | g0/0/1    | 10.1.250.5  | 255.255.255.252 | N/A       |
| CR1      | loopback0 | 10.1.255.1  | 255.255.255.255 | N/A       |
| CR1      | tunnel0   | 172.16.0.2  | 255.255.255.252 | N/A       |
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

### Branch Office

| Device   | Interface | IP Address  | Subnet Mask     | Gateway   |
|----------|-----------|-------------|-----------------|-----------|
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



