# Verification Layer3

## Phase 2: IP Addressing Assignment, InterVLAN Routing, HSRP, Static and Dynamic Routing, Inter-Site Connectivity

### 2.1 - IP Addressing Assignment

**Objective:** Verify that the routed interfaces, SVIs and loopback interfaces on the routers and switches have the correct IP addresses and subnet masks, according to the IP addressing plan

**Device:** DSW1

**Command:** `show ip interface brief`

**Expected:**

- The SVIs (VLAN10-IT, VLAN20-HR, VLAN30-SERVERS, VLAN60-GUESTS and VLAN77-MANAGEMENT) have the correct IP addresses and are in up/up state
- Loopback0 and GigabitEthernet0/1 have the correct IP addresses and are in up/up state

**Result:**

![DSW1 ip interface brief](../images/Layer3/dsw1-ipInterfaceBrief.png)

### 2.2 - InterVLAN Routing

**Objective:** Verify that end devices can reach their default gateway and communicate with the other VLANs in the main office

**Device:** PC1-VLAN10-IT (10.1.10.21/24)

**Commands:**

`ping 10.1.10.1`  
`ping 10.1.20.20`  
`ping 10.1.30.10`

**Expected:**

- All pings are successful

**Results:**

![PC1-VLAN10-IT pinging its default gateway](../images/Layer3/PC1-VLAN10-IT-ping1.png)
![PC1-VLAN10-IT pinging VLAN20-HR](../images/Layer3/PC1-VLAN10-IT-ping2.png)
![PC1-VLAN10-IT pinging VLAN30-SERVERS](../images/Layer3/PC1-VLAN10-IT-ping3.png)

### 2.3 - Hot Standby Router Protocol (HSRP)

**Objective:** Verify the HSRP configuration, which provides default gateway redundancy for the internal networks at the distribution layer. The HSRP roles are aligned with the per-VLAN spanning-tree root bridge roles, to avoid non-optimal traffic paths and balance the load between the distribution switches

**Device:** DSW3

**Commands:**

`show standby brief`\
`show running-config | begin Vlan40`

**Expected:**

- DSW3 is the active router for VLAN40-ENGINEERING and VLAN50-FINANCE, with a priority of 150 and preemption enabled
- DSW3 is the standby router for VLAN60-GUESTS and VLAN77-MANAGEMENT

**Results:**

![DSW3 HSRP roles and configuration](../images/Layer3/dsw3-standbyBrief.png)
![DSW3 HSRP roles and configuration](../images/Layer3/dsw3-standbyRunning.png)

### 2.4 - Static and Dynamic Routing

**Objective:** Verify the static and default routes on the uplinks from the distribution switches to the core routers and to the ISP. Confirm that the OSPF adjacencies form successfully and that the internal networks are advertised dynamically across single-area OSPF

**Device:** DSW1

**Commands:**

`show ip route static`\
`show ip route`\
`show run | section ospf`\
`show ip ospf neighbor`\
`show ip ospf database`

**Expected:**

- DSW1 has the appropriate default routes to reach destinations beyond its directly connected networks
- DSW1 advertises its internal VLAN networks, loopback interface and routed uplinks to the core router through OSPF
- DSW1 forms an adjacency with each directly connected OSPF neighbour in the main office (DSW2 and CR1)
- DSW1 is the DR on the link with CR1 and the BDR on the link with DSW2
- DSW1 has the same link-state database as the other OSPF devices in the area, reflecting the same OSPF topology

**Results:**

![DSW1 routing table-static entries](../images/Layer3/dsw1-ipRouteStatic.png)
![DSW1 routing table](../images/Layer3/dsw1-ipRoute.png)
![DSW1 running-config ospf](../images/Layer3/dsw1-sectionOspf.png)
![DSW1 adjacency table](../images/Layer3/dsw1-ipOspfNeighbour.png)
![DSW1 link-state database](../images/Layer3/dsw1-ipOspfDatabase.png)

**Device:** CR1

**Commands:**

`show ip route static`\
`show ip route`\
`show run | section ospf`\
`show ip ospf neighbor`\
`show ip ospf database`

**Expected:**

- CR1 has the appropriate default routes to reach destinations beyond its directly connected networks
- CR1 advertises its loopback interface and routed downlinks to the distribution switches through OSPF
- CR1 forms an adjacency with each directly connected OSPF neighbour in the main office (DSW1 and DSW2)
- CR1 is the BDR on both links, due to having the lowest numerical loopback IP address
- CR1 has the same link-state database as the other OSPF devices in the area, reflecting the same OSPF topology

**Results:**

![CR1 routing table-static entries](../images/Layer3/cr1-ipRouteStatic.png)
![CR1 routing table](../images/Layer3/cr1-ipRoute.png)
![CR1 running-config ospf](../images/Layer3/cr1-sectionOspf.png)
![CR1 adjacency table](../images/Layer3/cr1-ipOspfNeighbour.png)
![CR1 link-state database](../images/Layer3/cr1-ipOspfDatabase.png)

**Device:** ISPRouter

**Commands:**

`show ip route`

Expected:

- Static routes are installed to reach both the main office and branch office networks

**Results:**

![ISPRouter routing table](../images/Layer3/isp-ipRoute.png)

### 2.5 - GRE Tunnel and Inter-Site OSPF Adjacency

**Objective:** Verify the GRE tunnel between the core routers is up, that OSPF forms an adjacency across it, and that routes from the remote site are learned through the tunnel

**Device:** CR2

**Commands:**

`show ip route static`\
`show interfaces tunnel0`\
`show run | section Tunnel0`\
`ping 172.16.0.1`\
`show ip ospf neighbor`\
`show ip route ospf`\
`show ip ospf database`\
`traceroute 10.1.10.21`

**Expected:**

- A static route to the remote core router's physical (tunnel destination) address via the ISP, not via the tunnel
- Tunnel0 is up, line protocol is up, with the correct tunnel source (s0/1/1 - 203.0.113.6), destination (203.0.113.2), and Tunnel protocol/transport GRE/IP
- Tunnel interface has correct IP addressing, subnet mask, MTU, source interface and destination IP
- Ping to the remote tunnel IP succeeds
- The neighbour on Tunnel0 is in FULL state, with no DR/BDR role (FULL/ -) indicating a point-to-point network type
- Remote site subnets appear as `O` (same area) with Tunnel0 as the exit interface
- The traceroute to a main office PC shows the tunnel IP as the first hop

**Results:**

![CR2 routing table-static entries](../images/Layer3/cr2-ipRouteStatic.png)
![CR2 Tunnel0 interface](../images/Layer3/cr2-interfacesTunnel0.png)
![CR2 running-config Tunnel0](../images/Layer3/cr2-runningTunnel0.png)
![CR2 ping endpoint Tunnel0](../images/Layer3/cr2-pingTunnel0.png)
![CR2 adjacency table](../images/Layer3/cr2-ipOspfNeighbour.png)
![CR2 routing table-OSPF entries](../images/Layer3/cr2-ipRouteOspf.png)
![CR2 link-state database](../images/Layer3/cr2-ipOspfDatabase.png)
![CR2 traceroute to VLAN10-IT endpoint device](../images/Layer3/cr2-tracerouteVLAN10-IT.png)
