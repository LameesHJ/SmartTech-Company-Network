# SmartTech Company Network

A two-site enterprise network designed and built in **Cisco Packet Tracer** for the NET461 Computer Network II course at Yanbu Industrial College (Semester 481, 2026).

SmartTech has its headquarters in **Jeddah** and a branch in **London**. Each site is segmented into departmental VLANs, routed with router-on-a-stick, and the two sites are joined over a serial WAN running OSPF. A central server in Jeddah provides DHCP, DNS and HTTP to both sites.

![Network topology](images/topology.png)

## Features

| Area | Implementation |
| --- | --- |
| Segmentation | VLANs 10 IT, 20 HR, 30 Finance, 40 Sales, 50 Servers, 60 Wireless, 99 Management |
| Switching | 802.1Q trunks; two redundant links between the Jeddah switches (PVST blocks one) |
| Inter-VLAN routing | Router-on-a-stick: 7 sub-interfaces on R3-JED, 5 on R1-LONDON |
| Routing | Single-area OSPF (area 0), passive LAN sub-interfaces |
| Services | DHCP (7 pools) with `ip helper-address` relay, DNS and HTTP on SRV1-JED |
| Wireless | WPA2-PSK access point per site: `SmartTech-JED` (channel 6), `SmartTech-LON` (channel 1) |
| Secure management | SSH version 2 only on all routers and switches, local user authentication |
| Device hardening | Enable secret, console password with 5-minute timeout, password encryption, login banner |
| Switch port security | Port security (max 2 MACs, sticky, shutdown on violation) on user and server ports; unused ports shut down |
| Traffic control | Named extended ACLs on both site routers (see below) |

## Access control lists

| ACL | Router / interface | Rule |
| --- | --- | --- |
| JED-PROTECT | R3-JED `Fa1/0.20` out | Jeddah IT (`192.168.10.0/24`) cannot reach Jeddah HR (`192.168.20.0/24`), except admin host `192.168.10.10` |
| LON-PROTECT | R1-LONDON `Fa0/0.20` in | London HR (`172.16.20.0/24`) cannot reach Jeddah IT (`192.168.10.0/24`) |

Both lists end with `permit ip any any`, which overrides the implicit deny so only the named traffic is blocked.

## Addressing plan

| VLAN | Name | Jeddah | London |
| --- | --- | --- | --- |
| 10 | IT | 192.168.10.0/24 | — |
| 20 | HR | 192.168.20.0/24 | 172.16.20.0/24 |
| 30 | Finance | 192.168.30.0/24 | 172.16.30.0/24 |
| 40 | Sales | 192.168.40.0/24 | 172.16.40.0/24 |
| 50 | Servers | 192.168.50.0/24 | — |
| 60 | Wireless | 192.168.60.0/24 | 172.16.60.0/24 |
| 99 | Management | 192.168.99.0/24 | 172.16.99.0/24 |

The third octet equals the VLAN ID and the gateway is always `.1`. WAN links use /30 subnets: `10.0.0.0/30` (R1-LONDON ↔ R2-WAN) and `10.0.0.4/30` (R3-JED ↔ R2-WAN).

| Router | OSPF router ID | Advertises |
| --- | --- | --- |
| R1-LONDON | 1.1.1.1 | 10.0.0.0/30, 172.16.0.0/16 |
| R2-WAN | 2.2.2.2 | 10.0.0.0/30, 10.0.0.4/30 |
| R3-JED | 3.3.3.3 | 10.0.0.4/30, 192.168.0.0/16 |

## Verification results

| Test | Result |
| --- | --- |
| Sub-interfaces on R3-JED | All up/up |
| SRV1-JED (VLAN 50) → SW1-JED (VLAN 99) | Success, TTL 254 (one routed hop) |
| OSPF adjacency on R1-LONDON | Neighbor 2.2.2.2 in FULL state |
| OSPF routes | R1 learns all 7 Jeddah subnets; R3 learns all 5 London subnets |
| SRV1-JED → SW1-LON across the WAN | Success, TTL 252 (three routers) |
| Wireless laptop JED-Sales → SRV1-JED | 4/4 replies, TTL 127 |

## Repository contents

```
packet-tracer/SmartTech_Company_Network.pkt   Packet Tracer project file
configs/                                      Running configuration of every router and switch
docs/SmartTech_Project_Report.docx            Full project report
docs/SmartTech_Presentation.pdf               Presentation slides
images/topology.png                           Logical topology diagram
```

Open the `.pkt` file with Cisco Packet Tracer 8.x or later.

## Changes after submission

The `.pkt` file and `configs/` reflect an updated version made after the course submission. The report in `docs/` describes the submitted version.

- JED-PROTECT moved from the physical interface `Fa1/0` to the HR sub-interface `Fa1/0.20`, the correct placement for router-on-a-stick.
- LON-PROTECT corrected to match London HR (`172.16.20.0/24`) and applied inbound on `Fa0/0.20`; it previously used Jeddah subnets and had no effect.
- Added device hardening and switch port security.

## Possible improvements

A Layer 3 switch instead of router-on-a-stick, EtherChannel between the Jeddah switches, a backup WAN link, an IPsec VPN between the sites, and WPA2-Enterprise with RADIUS for wireless users.

## Team

Lamees Hajaj · Shahad Alshahwan · Shahad Alghamdi · Sana Kurdi

Instructor: Ms. Boshra Albarakati — Yanbu Industrial College, Computer Science and Engineering Department
