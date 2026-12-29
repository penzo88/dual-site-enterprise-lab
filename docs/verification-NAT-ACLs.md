# Verification NAT and ACLs

## Phase 4: NAT and ACLs

### 4.1 - NAT

**Objective:** Verify that the internal networks are translated to the public address when they reach the ISP side, using PAT (overload), and that tunnel traffic between the core routers is not translated.

**Device:** CR1 (main office)

**Commands:**

`show run | include ip nat inside source list`\
`show access-lists 1`\
`show ip nat statistics`\
`ping 10.2.255.1` (CR2 interface Loopback0)

**Expected:**

- Standard ACL 1 selects the internal networks (10.1.0.0/16) for translation, and the NAT rule overloads on the outside interface (Serial0/1/0) to use PAT
- The NAT inside interfaces are GigabitEthernet0/0/0 and GigabitEthernet0/0/1, and the NAT outside interface is Serial0/1/0
- The NAT statistics show that translations are happening and are marked as dynamic
- No translation appears for the tunnel traffic (172.16.0.0/30) between CR1 and CR2

**Results:**

![CR1 NAT inside source list](../images/NATandACLs/cr1-runningNAT-sourceList.png)
![CR1 standard ACL 1](../images/NATandACLs/cr1-accessList1.png)
![CR1 NAT statistics](../images/NATandACLs/cr1-NAT-statistics.png)

**Device:** PC1-VLAN10-IT (main office)

**Commands:**

`ping 203.0.113.5` (ISP interface Serial0/1/1)

**Expected:**

- The ping to the ISP-side address is successful

**Results:**

![PC1-VLAN10-IT ping to the ISP side](../images/NATandACLs/PC1-VLAN10-IT-ping.png)

**Device:** PC3-VLAN20-HR (main office)

**Commands:**

`ping 203.0.113.5` (ISP interface Serial0/1/1)

**Expected:**

- The ping to the ISP-side address is successful

**Results:**

![PC3-VLAN20-HR ping to the ISP side](../images/NATandACLs/PC3-VLAN20-HR-ping.png)

**Device:** CR1 (main office)

**Commands:**

`show ip nat translations`

**Expected:**

- The inside local addresses of PC1-VLAN10-IT (10.1.10.20) and PC3-VLAN20-HR (10.1.20.20) are translated to the inside global address of Serial0/1/0 (203.0.113.2)

**Results:**

![CR1 NAT translations](../images/NATandACLs/cr1-NAT-translations.png)

### 4.2 - ACLs

**Objective:** Verify that the ACCESS-TO-SERVERS ACL restricts the traffic towards VLAN30-SERVERS to the permitted sources and services, and that the permitted traffic still works.

**Device:** DSW1 (main office)

**Commands:**

`show run | section access-list extended ACCESS-TO-SERVERS`\
`show run | section Vlan30`

**Expected:**

- The list permits management, IT and branch traffic, plus DNS, DHCP, HTTP/HTTPS, NTP and TFTP, to the servers
- ACCESS-TO-SERVERS is applied outbound on interface Vlan30

**Results:**

![DSW1 ACL configuration](../images/NATandACLs/dsw1-access-to-servers.png)
![DSW1 ACL applied to interface Vlan30](../images/NATandACLs/dsw1-runningVLAN30-SERVERS.png)

**Device:** PC1-VLAN10-IT (main office, permitted test)

**Commands:**

`ping 10.1.30.10`\
`nslookup cr1.main.local`

**Expected:**

- The ping to the server is successful, matching the ACE 30 for VLAN10-IT
- The name resolves; ACE 30 permits all IP traffic from VLAN10-IT, including DNS, and since ACEs are processed in sequential order, the query matches there first. ACEs 40 and 50, which allow DNS for everyone, therefore only apply to traffic not already matched by an earlier entry

**Results:**

![PC1-VLAN10-IT permitted traffic](../images/NATandACLs/PC1-VLAN10-IT-permitted.png)

**Device:** PC3-VLAN20-HR (main office, permitted test)

**Commands:**

`ping cr2.branch.local`

**Expected:**

- The name resolves and the ping is successful; ACE 40 permits DNS for everyone and is the first matching rule that the ACL encounters when the source is outside VLAN77-MANAGEMENT or VLAN10-IT

**Results:**

![PC3-VLAN20-HR permitted traffic](../images/NATandACLs/PC3-VLAN20-HR-permitted.png)

**Device:** PC3-VLAN20-HR (main office, denied test)

**Commands:**

`ping 10.1.30.10`

**Expected:**

- The ping to the server fails with a `Destination host unreachable` reply

**Results:**

![PC3-VLAN20-HR denied traffic](../images/NATandACLs/PC3-VLAN20-HR-denied.png)

**Device:** DSW3 (branch office)

**Commands:**

`copy running-config tftp:`

**Expected:**

- The running configuration is copied to the TFTP server from the branch office, and the transfer ends with `[OK]`

**Results:**

![DSW3 TFTP permitted](../images/NATandACLs/dsw3-TFTPpermitted.png)

**Device:** DSW1 (main office)

**Commands:**

`show ip access-list ACCESS-TO-SERVERS`

**Expected:**

- The counter on the permit line for VLAN10-IT increases after the ping and nslookup from PC1-VLAN10-IT
- The counter on the final `deny ip any any` line increases after the denied ping from PC3-VLAN20-HR
- The counter on the DNS permit line increases after the ping by FQDN from PC3-VLAN20-IT
- The counter on the TFTP permit line for the branch office increases after the backup from DSW3
- The counters on the NTP permit lines increase for the main office, branch office and tunnel subnets
- NTP packets from ASW3 and ASW4 match the permit line for 10.2.77.0/24, since the VLAN77-MANAGEMENT SVI is their only routed interface and is used as the packet source

**Results:**

![DSW1 ACL match counters](../images/NATandACLs/dsw1-access-to-servers-counters.png)

**Device:** DSW2 (main office)

**Commands:**

`show run | section access-list extended GUESTS-ISOLATION`\
`show run | section Vlan60`

**Expected:**

- The list denies access to every other VLAN in both the main office and the branch office
- The list permits DHCP, DNS queries and all remaining traffic, such as internet access
- GUESTS-ISOLATION is applied inbound on interface Vlan60

**Results:**

![DSW2 ACL configuration](../images/NATandACLs/dsw2-guests-isolation.png)
![DSW2 ACL applied to interface Vlan60](../images/NATandACLs/dsw2-runningVLAN60-GUESTS.png)

**Device:** PC0-VLAN60-GUESTS (main office)

**Commands:**

`ipconfig /release`\
`ipconfig /renew`\
`nslookup asw1.main.local`\
`ping 10.1.30.10` (DNS server)\
`ping 203.0.113.100` (ISP interface Loopback0)

**Expected:**

- The PC receives its IP addressing through DHCP
- The name resolves successfully
- The ping to the server fails
- The ping to the ISP interface is successful

**Results:**

![PC0-VLAN60-GUESTS IP configuration](../images/NATandACLs/PC0-VLAN60-GUESTS-dhcpRenew.png)
![PC0-VLAN60-GUESTS DNS and denied ping](../images/NATandACLs/PC0-VLAN60-GUESTS-DNS-pingDenied.png)
![PC0-VLAN60-GUESTS permitted ping](../images/NATandACLs/PC0-VLAN60-GUESTS-pingPermitted.png)

**Device:** DSW2 (main office)

**Commands:**

`show access-list GUESTS-ISOLATION`

**Expected:**

- The counter on the DHCP permit line increases after PC0-VLAN60-GUESTS releases its address and renews it
- The counter on the DNS permit line increases after the name lookup for asw1.main.local
- The counter on the deny line for VLAN30-SERVERS increases after the ping to the server
- The counter on the final permit line for any other traffic increases after the ping to the ISP interface Loopback0

**Results:**

![DSW2 GUESTS-ISOLATION counters](../images/NATandACLs/dsw2-guests-isolation-counters.png)

**Device:** DSW4 (branch office)

**Commands:**

`show run | section access-list extended SSH-MANAGEMENT-ONLY`\
`show run | begin line vty`

**Expected:**

- The list permits only the management VLANs
- SSH-MANAGEMENT-ONLY is applied inbound on all vty lines (line vty 0 15)

**Results:**

![DSW4 ACL configuration](../images/NATandACLs/dsw4-running-SSH-management-only.png)
![DSW4 ACL applied to line vty 0 15](../images/NATandACLs/dsw4-runningLineVty.png)

**Device:** PC10-VLAN77-MANAGEMENT (branch office, permitted test)

**Commands:**

`ssh -l admin 10.2.77.3` (DSW4)

**Expected:**

- The SSH connection is successful and the user is prompted for the password

**Results:**

![PC10-VLAN77-MANAGEMENT successful SSH connection](../images/NATandACLs/PC10-VLAN77-MANAGEMENT-successfulSSH.png)

**Device:** PC4-VLAN40-ENGINEERING (branch office, denied test)

**Commands:**

`ssh -l admin 10.2.77.3` (DSW4)

**Expected:**

- The SSH connection is rejected

**Results:**

![PC4-VLAN40-ENGINEERING rejected SSH connection](../images/NATandACLs/PC4-VLAN40-ENGINEERING-rejectedSSH.png)

**Device:** DSW4 (branch office)

**Commands:**

`show access-list SSH-MANAGEMENT-ONLY`

**Expected:**

- The counter on the permit line for 10.2.77.0/24 increases after PC10-VLAN77-MANAGEMENT connects through SSH
- The counter on the `deny any` line increases after PC4-VLAN40-ENGINEERING attempts to connect through SSH

**Results:**

![DSW4 SSH ACL counters](../images/NATandACLs/dsw4-SSH-management-only-counters.png)
