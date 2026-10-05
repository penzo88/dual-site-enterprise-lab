# Enterprise Two-sites networking lab

A Cisco Packet Tracer networking lab simulating a two-sites network topology: a main office and a branch office, each built on a three-tier hierarchical design (access, distribution and core) and connected through a single ISP.

The project is version-controlled with Git as a way to practice change tracking, keep clean backups, and help documenting the build-up phase by phase.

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






