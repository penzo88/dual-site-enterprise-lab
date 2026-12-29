# Verification IP Services

## Phase 3: DHCP, DNS, NTP, TFTP

### 3.1 - DHCP

**Objective:** Verify the DHCP configuration at each site. The two sites deliberately use different techniques for configuration practice: a dedicated DHCP server in the main office and the distribution switch DSW3 acting as the DHCP server in the branch office

**Device:** Server0-VLAN30-SERVERS (main office)

**Commands:**

DHCP service pools (Services > DHCP)

**Expected:**

- DHCP pools exist on the server for each main office VLAN, using the HSRP virtual IP as the default gateway
- Each pool uses a 255.255.255.0 subnet mask, with client addressing starting from .20 to reserve space for static addressing

**Results:**

![Server0 DHCP VLAN10-IT pool](../images/IPServices/DHCP-VLAN10-IT.png)
![Server0 DHCP VLAN20-HR pool](../images/IPServices/DHCP-VLAN20-HR.png)

**Device:** PC1-VLAN10-IT (main office)

**Commands:**

`ipconfig /all`

**Expected:**

- PC1-VLAN10-IT receives the correct IP address, default gateway and DNS server from the right pool

**Results:**

![PC1-VLAN10-IT ipconfig /all](../images/IPServices/PC1-VLAN10-IT-ipconfig.png)

**Device:** PC3-VLAN20-HR (main office)

**Commands:**

`ipconfig /all`

**Expected:**

- PC3-VLAN20-HR receives the correct IP address, default gateway and DNS server from the right pool

**Results:**

![PC3-VLAN20-HR ipconfig /all](../images/IPServices/PC3-VLAN20-HR-ipconfig.png)

**Device:** PC6-VLAN50-FINANCE (branch office)

**Commands:**

`ipconfig /all`

**Expected:**

- PC6-VLAN50-FINANCE receives the correct IP address, default gateway and DNS server from the right pool

**Results:**

![PC6-VLAN50-FINANCE ipconfig /all](../images/IPServices/PC6-VLAN50-FINANCE.png)

**Device:** DSW3 (branch office)

**Commands:**

`show run | begin ip dhcp`\
`show ip dhcp pool`\
`show ip dhcp binding`

**Expected:**

- DHCP pools exist for VLAN40-ENGINEERING, VLAN50-FINANCE and VLAN60-GUESTS, each with the correct network, default router and DNS server (10.1.30.10)
- The addresses 10.2.40.1-19, 10.2.50.1-19 and 10.2.60.1-19 are excluded from the pools, reserved for gateways and static devices
- The default router handed out in each pool is the HSRP virtual IP of that VLAN
- Each pool shows the correct leased addresses (2 for VLAN40-ENGINEERING and VLAN50-FINANCE, 1 for VLAN60-GUESTS)
- The bindings list shows the end devices of each VLAN holding an address from the right pool, with a MAC address and lease expiration

**Results:**

![DSW3 DHCP running configuration](../images/IPServices/dsw3-runningBeginIpDhcp.png)
![DSW3 show ip dhcp pool](../images/IPServices/dsw3-ipDhcpPool.png)
![DSW3 show ip dhcp binding](../images/IPServices/dsw3-ipDhcpBinding.png)

### 3.2 - DNS

**Objective:** Verify that the DNS server holds the records for the network devices and that clients at both sites resolve their FQDNs through it.

**Device:** Server0-VLAN30-SERVERS (main office)

**Commands:**

DNS service record table (Services > DNS)

**Expected:**

- A records exist for each access switch, pointing to its management IP address
- A records exist for the distribution switches and core routers, pointing to their loopback addresses

**Results:**

![Server0 DNS A records](../images/IPServices/Server0-DNS-configuration.png)

**Device:** PC1-VLAN10-IT (main office)

**Commands:**

`nslookup dsw1.main.local`\
`ping cr1.main.local`\
`ping asw3.branch.local`

**Expected:**

- The nslookup resolves dsw1.main.local to the correct address, answered by the DNS server
- The ping to cr1.main.local is successful
- The ping to asw3.branch.local is successful, across the GRE tunnel

**Results:**

![PC1-VLAN10-IT nslookup](../images/IPServices/PC1-VLAN10-IT-nslookup.png)

![PC1-VLAN10-IT ping to main office by FQDN](../images/IPServices/PC1-VLAN10-IT-pingMainOffice.png)

![PC1-VLAN10-IT ping to branch office by FQDN](../images/IPServices/PC1-VLAN10-IT-pingBranchOffice.png)

**Device:** PC7-VLAN50-FINANCE (branch office)

**Commands:**

`ipconfig /all`\
`nslookup dsw1.main.local`\
`ping cr1.main.local`

**Expected:**

- The DNS server received through DHCP is 10.1.30.10
- The nslookup resolves dsw1.main.local through the DNS server in the main office, across the GRE tunnel
- The ping to cr1.main.local is successful

**Results:**

![PC7-VLAN50-FINANCE DNS configuration](../images/IPServices/PC7-VLAN50-FINANCE-ipconfig.png)

![PC7-VLAN50-FINANCE nslookup](../images/IPServices/PC7-VLAN50-FINANCE-nslookup.png)

![PC7-VLAN50-FINANCE ping to main office by FQDN](../images/IPServices/PC7-VLAN50-FINANCE-pingMainOffice.png)

### 3.3 - NTP

**Objective:** Verify that the network devices synchronise their clocks with the NTP server in the main office, including the branch office devices across the GRE tunnel.

**Device:** Server0-VLAN30-SERVERS (main office)

**Commands:**

NTP service (Services > NTP)

**Expected:**

- The NTP service is running and authentication is enabled

**Results:**

![Server0 NTP service](../images/IPServices/Server0-NTP-configuration.png)

**Device:** CR2 (branch office)

**Commands:**

`show run | include ntp`\
`show ntp status`\
`show ntp associations`\
`show clock detail`

**Expected:**

- CR2 is configured with 10.1.30.10 as its NTP server
- The clock is synchronised, with 10.1.30.10 as the reference
- 10.1.30.10 appears as the selected association
- The time source is NTP

**Results:**

![CR2 show run | include ntp](../images/IPServices/cr2-runningNTP.png)
![CR2 show ntp status](../images/IPServices/cr2-NTPstatus.png)
![CR2 show ntp associations](../images/IPServices/cr2-NTPassociations.png)
![CR2 show clock detail](../images/IPServices/cr2-clockDetail.png)

### 3.4 - TFTP

**Objective:** Verify that the network devices back up their configuration to the TFTP server, including the branch office devices across the GRE tunnel.

**Device:** Server0-VLAN30-SERVERS (main office)

**Commands:**

TFTP service file list (Services > TFTP)

**Expected:**

- The TFTP service is enabled
- The backup running-configs of CR1 and CR2 appear in the file list after the transfers

**Results:**

![Server0 TFTP file list](../images/IPServices/Server0-TFTP-files.png)

**Device:** CR1 (main office)

**Commands:**

`copy running-config tftp:`

**Expected:**

- The running configuration is copied to the TFTP server (10.1.30.11) as CR1-confg, and the transfer ends with `[OK]`

**Results:**

![CR1 copy to TFTP](../images/IPServices/cr1-copyToTFTP.png)

**Device:** CR2 (branch office)

**Commands:**

`copy tftp: running-config`

**Expected:**

- The file CR2-confg is copied from the TFTP server (10.1.30.11) to the running configuration, and the transfer ends with `[OK]`

**Results:**

![CR2 copy from TFTP](../images/IPServices/cr2-copyFromTFTP.png)
