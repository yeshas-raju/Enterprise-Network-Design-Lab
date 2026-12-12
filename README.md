# Enterprise Network Design Lab (Cisco Packet Tracer)

A hands-on build of a small enterprise network: a redundant HQ campus, an edge firewall with a DMZ, a simulated ISP and internet, and a branch site. I built it phase by phase in Cisco Packet Tracer and tested each phase before moving on.

![Topology](images/topology.png)

## What's in this repo

| Folder | Contents |
|---|---|
| `packet-tracer/` | The Packet Tracer file (`.pkt`). Open it in Cisco Packet Tracer 8.x. |
| `configs/` | Saved configuration of each configured device. |
| `images/` | Topology screenshot. |

## Devices

| Device | Model | Role |
|---|---|---|
| HQ-Core-1, HQ-Core-2 | Catalyst 3650-24PS | Layer 3 collapsed core: SVIs, HSRP, DHCP, STP root |
| HQ-Acc-1, HQ-Acc-2 | Catalyst 2960 | Access switches for user PCs |
| HQ-ASA | ASA 5506-X | Edge firewall with inside, DMZ and outside zones |
| DMZ-SW | Catalyst 2960 | DMZ switch (default config) |
| Web-SRV, DNS-SRV | Server-PT | DMZ web and DNS servers |
| ISP Router | Cisco 2911 | Simulated ISP and internet (8.8.8.0/24) |
| Branch-RTR | Cisco 2911 | Branch router: DHCP, NAT, VPN peer |
| Branch-SW | Catalyst 2960 | Branch switch (default config) |
| PC0-PC3, Branch-PC, Internet-PC | PC-PT | Test clients |

## IP addressing

| Network | Subnet | Gateway / notes |
|---|---|---|
| HQ VLAN 10 (Users) | 10.1.10.0/24 | HSRP virtual IP 10.1.10.1 (Core-1 .2, Core-2 .3) |
| HQ VLAN 20 (Admin) | 10.1.20.0/24 | HSRP virtual IP 10.1.20.1 (Core-1 .2, Core-2 .3) |
| VLAN 99 (core to ASA) | 10.1.99.0/24 | ASA inside 10.1.99.1, Core-1 .2, Core-2 .3 |
| DMZ | 172.16.50.0/24 | ASA dmz 172.16.50.1, Web-SRV .10, DNS-SRV .20 |
| HQ outside | 203.0.113.0/30 | ASA .1, ISP .2. Web server published as 203.0.113.10 |
| Branch WAN | 198.51.100.0/30 | ISP .1, Branch-RTR .2 |
| Branch LAN | 10.2.10.0/24 | Branch-RTR 10.2.10.1 (DHCP) |
| Internet | 8.8.8.0/24 | ISP 8.8.8.1 |

## What I built

### 1. Campus switching
- 802.1Q trunks between the core and access switches.
- An LACP EtherChannel (Port-channel 1) between the two core switches.
- Rapid-PVST+ with per-VLAN root bridges: Core-1 is root for VLAN 10, Core-2 for VLAN 20.
- PortFast and BPDU Guard on access ports.

### 2. Inter-VLAN routing and gateway redundancy
- SVIs on both core switches with `ip routing`.
- HSRPv2 with the active role split per VLAN: Core-1 active for VLAN 10, Core-2 active for VLAN 20. Uses priority 110 and preempt, so each VLAN fails over to the other core.
- DHCP pools on Core-1, with excluded addresses for gateways.

### 3. Edge firewall and DMZ (ASA 5506-X)
- Three security zones: inside (100), dmz (50), outside (0).
- Dynamic PAT for the HQ LAN (10.1.0.0/16) to the outside interface.
- Static NAT that publishes the DMZ web server (172.16.50.10) as 203.0.113.10.
- Outside ACL `OUTSIDE_IN` permitting only HTTP and ICMP to the web server. Inbound access to the campus is blocked by default.

### 4. Branch site
- Branch-RTR with a DHCP pool and NAT overload (PAT) to the internet.
- The NAT ACL excludes HQ-bound traffic, so it can go through the VPN instead.

### 5. Site-to-site VPN (configured)
- IKEv1 / IPsec between the ASA and Branch-RTR: AES-256, SHA, DH group 5, pre-shared key, crypto maps and interesting-traffic ACLs on both sides.

## Verification

| Test | Result |
|---|---|
| Trunks, EtherChannel and HSRP (`show interfaces trunk`, `show etherchannel summary`, `show standby brief`) | Working |
| PCs get DHCP addresses and ping across VLANs | Working |
| Internet-PC opens the DMZ web server at http://203.0.113.10 | Working |
| Internet-PC cannot reach an HQ PC (10.1.10.11) | Blocked as intended |
| Branch-PC gets DHCP and pings 8.8.8.8 | Working |

## Known limitations

Packet Tracer only simulates a subset of IOS and ASA features, so a few things didn't fully work:

- **The site-to-site VPN tunnel did not come up.** Phase 1 stayed at `MM_NO_STATE`. Both ends are configured. Packet Tracer's ASA lacks some features used in real deployments (for example the `esp` ACL keyword and twice NAT / NAT exemption), and I stopped troubleshooting there.
- **HQ-to-DMZ traffic through the ASA** was still under troubleshooting when I moved on (suspected Packet Tracer object-NAT behaviour).
- DMZ-SW and Branch-SW use their default configuration (all ports in VLAN 1), so there are no config files for them.
- Credentials and keys in the configs (for example the VPN pre-shared key) are lab-only values.

## Skills practised

VLANs, 802.1Q trunking, LACP EtherChannel, Rapid-PVST+, SVIs and inter-VLAN routing, HSRPv2, DHCP, Cisco ASA security levels, PAT and static NAT, extended ACLs, DMZ design, IKEv1/IPsec site-to-site VPN, and troubleshooting with `ping`, `traceroute`, `nslookup` and `show` commands.
