# Verification Layer2

## Phase 1: Layer2 Switching, VLAN Segmentation, STP Election and Access Ports Management

### 1.1 - VLAN assignment

**Objective:** Verify VLAN configuration per department and broadcast domain segmentation

**Device:** ASW1

**Command:** `show vlan brief`

**Expected:**

- VLAN10-IT active on ports f0/1-2
- VLAN60-GUESTS active on port f0/15
- VLAN77-MANAGEMENT active on port g0/1
- VLAN88 native
- VLAN99-BLACKHOLE with unused access ports

**Result:**

![ASW1 vlan brief](../images/Layer2/asw1-vlanBrief.png)

### 1.2 - 802.1Q Trunk Interfaces

**Objective:** Verify that links connecting to other switches are configured as trunks with 802.1q encapsulation, carrying only the relevant VLANs. Confirm native VLAN is consistent across all trunk links

**Device:** DSW1

**Command:** `show interfaces trunk`

**Expected:**

- Interfaces f0/10-11 and f0/21-24 status trunking with encapsulation 802.1q, native VLAN 88
- Trunk link on f0/10 (connected to ASW1) carries VLAN10-IT, VLAN60-GUESTS and VLAN77-MANAGEMENT
- Trunk link on f0/11 (connected to ASW2) carries VLAN20-HR, VLAN30-SERVERS and VLAN77-MANAGEMENT
- Trunk link on f0/21-24 (connected to DSW2) carry VLANs 10,20,30,60,77

**Result:**

![DSW1 interfaces trunking](../images/Layer2/dsw1-interfacesTrunk.png)

**Device:** DSW2

**Command:** `show interfaces trunk`

**Expected:**

- Interfaces f0/10-11 and f0/21-24 status trunking with encapsulation 802.1q, native VLAN 88
- Trunk link on f0/10 (connected to ASW2) carries VLAN20-HR, VLAN30-SERVERS and VLAN77-MANAGEMENT
- Trunk link on f0/11 (connected to ASW1) carries VLAN10-IT, VLAN60-GUESTS and VLAN77-MANAGEMENT
- Trunk link on f0/21-24 (connected to DSW1) carry VLANs 10,20,30,60,77

**Result:**

![DSW2 interfaces trunking](../images/Layer2/dsw2-interfacesTrunk.png)

### 1.3 - Access Ports Configuration

**Objective:** Verify that end-device access ports are assigned to the correct VLAN and unused ports are administratively shutdown and assigned to VLAN99-BLACKHOLE

**Device:** ASW1

**Command:** `show interfaces status`

**Expected:**

- f0/1-2 connected to VLAN10-IT
- f0/3-9, f0/12-14, f0/16-24, g0/2 disabled and assigned to VLAN99-BLACKHOLE
- f0/15 connected to VLAN60

**Result:**

![ASW1 access status interfaces](../images/Layer2/asw1-interfacesStatus1.png)
![ASW1 access status interfaces](../images/Layer2/asw1-interfacesStatus2.png)

### 1.4 - Port-security Configuration

**Objective:** Verify that port security restricts the number of permitted mac-addresses on end-device access ports and applies the configured violation action when the limit is exceeded

**Device:** ASW1

**Command:** `show port-security`

**Expected:**

- f0/1-2, f0/15 (VLAN10-IT and VLAN60-GUESTS) are registered with port-security and violation mode is 'restrict'
- g0/1 (VLAN77-MANAGEMENT) is registered with port-security and violation mode is 'shutdown'
- a maximum of 1 mac-addresses per port is configured in VLAN10-IT and VLAN77-MANAGEMENT
- a maximum of 3 mac-addresses per port is configured in VLAN60-GUESTS

**Result:**

![ASW1 port-security](../images/Layer2/asw1-portSecurity.png)

### 1.5 - Layer2 Etherchannel

**Objective:** Verify that the physical links between distribution switches are bundled into a single logical Layer 2 EtherChannel, providing increased bandwidth and link redundancy

**Device:** DSW3

**Command:** `show etherchannel summary`

**Expected:**

- Po1 is up, interfaces f0/21-24 are part of port-channel 1, protocol used is LACP

**Result:**

![DSW3 etherchannel status](../images/Layer2/dsw3-etherchannelSummary.png)

### 1.6 - Spanning-Tree Configuration per VLAN

**Objective:** Verify per VLAN STP root bridge election to balance traffic across distribution switches and Layer2 paths. Confirm end-device facing ports are enabled with portfast for fast convergence and bpduguard for best security practice

**Device:** DSW3

**Commands:**

- `show spanning-tree active`
- `show spanning-tree summary`

**Expected:**

- DSW3 is root bridge for VLAN40-ENGINEERING and VLAN50-FINANCE
- DSW3 is using rapid PVST
- Po1 is seen as a single link

**Result:**

![DSW3 spanning-tree information](../images/Layer2/dsw3-spanning-treeActive.png)
![DSW3 spanning-tree information](../images/Layer2/dsw3-spanning-treeSummary.png)

**Device:** DSW4

**Commands:**

- `show spanning-tree active`
- `show spanning-tree summary`

**Expected:**

- DSW4 is root bridge for VLAN60-GUESTS, VLAN77-MANAGEMENT and VLAN88-NATIVE (due to lowest mac-address tie breaker)
- DSW4 is using rapid PVST
- Po1 is seen as a single link

**Result:**

![DSW4 spanning-tree information](../images/Layer2/dsw4-spanning-treeActive.png)
![DSW4 spanning-tree information](../images/Layer2/dsw4-spanning-treeSummary.png)

**Objective**: Verify that PortFast is enabled on end-device-facing access ports to allow faster transition to the forwarding state, and that BPDU Guard protects against unexpected spanning-tree BPDUs

**Device:** ASW4

**Command:** `show running-config`

**Expected:**

- Portfast is enabled on interfaces f0/5-6, f0/15, g0/1
- BPDU guard is enabled on interfaces f0/5-6, f0/15, g0/1

**Result:**

![ASW4 Portfast and BPDU configuration](../images/Layer2/asw4-sectionInterface.png)
