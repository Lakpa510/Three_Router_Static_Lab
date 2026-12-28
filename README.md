<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,55:0EA5E9,100:22C55E&height=220&section=header&text=Three%20Router%20Static%20Lab&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Enterprise%20Network%20Lab%20%7C%20Static%20Routing%20%26%20VLANs&descAlignY=58&descSize=20" width="100%"/>
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,55:0EA5E9,100:22C55E&height=220&section=header&text=Three%20Router%20Static%20Lab&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Enterprise%20Network%20Lab%20%7C%20Static%20Routing%20%26%20VLANs&descAlignY=58&descSize=20" width="100%"/>

<img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white"/>
<img src="https://img.shields.io/badge/CCNA-Routing%20%26%20Switching-0B1220?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Routing-Static-14532D?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Network-IPv4-0369A1?style=for-the-badge"/>

**VLAN segmentation · Router-on-a-Stick · Serial WAN · Static & default routing · Route summarization**

</div>

---

## 📌 Project Overview

A three-router enterprise network designed, configured, and verified in **Cisco Packet Tracer** (Cisco 2811 and 4331 routers).

Two sites — **Gateway** and **IT Solution** — each run their own VLAN-segmented LANs and connect through an **ISP router** over point-to-point serial WAN links. The edge routers use **default routes** toward the ISP, while the ISP router holds **static routes** back to each site's LANs, giving full end-to-end reachability between data, VoIP, wired, and wireless networks.

```text
  Gateway Site                 ISP                   IT Solution Site
 ┌─────────────┐          ┌───────────┐          ┌──────────────────┐
 │ VLAN 2 Data │          │           │          │ VLAN 2 Wired LAN │
 │ VLAN 3 VoIP │──S0/1/0──┤  ISP      ├──S0/1/1──┤ VLAN 3 Wireless  │
 │ 2811 Router │  /30 WAN │ 4331      │  /30 WAN │ 4331 Router      │
 └─────────────┘          │ Lo0       │          └──────────────────┘
   default route ────────►│ 1.1.1.1   │◄──────── default route
                          └───────────┘
                     static routes to both sites
```

<div align="center">

<img src="./Screeshots/01-topology.png" width="760" alt="Three-router static lab topology in Cisco Packet Tracer"/>

*Lab topology — Gateway, ISP, and IT Solution sites.*

<img src="./Screeshots/02-Logical-Topology.jpeg" width="760" alt="Logical topology of the three-router static lab"/>

*Logical topology.*

</div>

## 🎯 Project Objectives

- Design a three-router enterprise network
- Implement IPv4 addressing and subnetting
- Configure VLAN-based network segmentation
- Implement Router-on-a-Stick (inter-VLAN routing)
- Configure IEEE 802.1Q trunking
- Establish point-to-point serial WAN connectivity
- Configure static and default routing
- Implement route summarization
- Verify end-to-end connectivity and troubleshoot with Cisco IOS commands

## ⚙️ Technologies & Concepts

| Technology | Implementation |
|---|---|
| IPv4 addressing | Subnetting across LANs and /30 WAN links |
| VLAN | Layer 2 segmentation (Data, VoIP, Wired, Wireless) |
| IEEE 802.1Q | VLAN trunking to the routers |
| Router-on-a-Stick | Inter-VLAN routing |
| Serial WAN | Point-to-point connectivity between sites |
| Static routing | Manual routes on the ISP router |
| Default routing | Gateway of last resort on both edge routers |
| Route summarization | Fewer routing-table entries |
| Loopback interface | Connectivity testing target (`1.1.1.1/32`) |

## 🖥️ Devices and Interfaces

| Device | Role | Interface / connection |
|---|---|---|
| Gateway Router (2811) | Gateway site router | `S0/1/0` to ISP Router; LAN/VLAN subinterfaces |
| ISP Router (4331) | WAN transit router | `S0/1/0` to Gateway; `S0/1/1` to IT Solution; `Loopback0` |
| IT Solution Router (4331) | IT Solution site router | `S0/1/1` to ISP Router; LAN/VLAN subinterfaces |
| Access switches (2960) | Connect local end devices | Access ports and 802.1Q trunks |
| End devices | PCs, VoIP phones, wireless clients | Connected to the relevant site VLAN |

## 🔢 IP Addressing Plan

### LANs and VLANs

| Site | VLAN | Purpose | Network | Default gateway |
|---|---:|---|---|---|
| Gateway (2811) | 3 | VoIP | `192.168.0.0/24` | `192.168.0.1` |
| Gateway (2811) | 2 | Data | `192.168.1.0/24` | `192.168.1.1` |
| IT Solution (4331) | 2 | Wired LAN | `192.168.2.0/25` | `192.168.2.1` |
| IT Solution (4331) | 3 | Wireless LAN | `192.168.2.128/25` | `192.168.2.254` |

### WAN and Loopback

| Device | Interface | IP address | Network |
|---|---|---|---|
| Gateway Router (2811) | `S0/1/0` | `16.245.239.1/30` | `16.245.239.0/30` |
| ISP Router (4331) | `S0/1/0` | `16.245.239.2/30` | `16.245.239.0/30` |
| ISP Router (4331) | `S0/1/1` | `16.245.239.5/30` | `16.245.239.4/30` |
| IT Solution Router (4331) | `S0/1/1` | `16.245.239.6/30` | `16.245.239.4/30` |
| ISP Router (4331) | `Loopback0` | `1.1.1.1/32` | `1.1.1.1/32` |

## 🛣️ Static Routing

The edge routers need only a **default route** toward the ISP; the ISP router holds the specific **static routes** back to each site.

**Gateway Router** — everything unknown goes to the ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 16.245.239.2
```

**IT Solution Router** — same idea, other side:

```cisco
ip route 0.0.0.0 0.0.0.0 16.245.239.5
```

**ISP Router** — specific routes to both sites' LANs:

```cisco
ip route 192.168.0.0 255.255.255.0   16.245.239.1
ip route 192.168.1.0 255.255.255.0   16.245.239.1
ip route 192.168.2.0 255.255.255.128 16.245.239.6
ip route 192.168.2.128 255.255.255.128 16.245.239.6
```

### Route Summarization

Each site's networks summarize into a single route:

| Site | Networks | Summary route |
|---|---|---|
| Gateway | `192.168.0.0/24` + `192.168.1.0/24` | `192.168.0.0/23` |
| IT Solution | `192.168.2.0/25` + `192.168.2.128/25` | `192.168.2.0/24` |

With summarization, the ISP router's four static routes collapse to two:

```cisco
ip route 192.168.0.0 255.255.254.0 16.245.239.1
ip route 192.168.2.0 255.255.255.0 16.245.239.6
```

## 🔍 Verification & Troubleshooting

```cisco
show ip interface brief
show ip route static
show vlan brief
show interfaces trunk
ping <destination-ip>
```

<div align="center">

<img src="./Screeshots/06-ping-success-to-loopback.png" width="760" alt="Successful ping to the ISP loopback 1.1.1.1 with 0 percent loss"/>

*Ping to the ISP loopback `1.1.1.1` — 4 sent, 4 received, 0% loss.*

<img src="./Screeshots/10-interface.png" width="760" alt="Interface summary showing interface status and IP addresses"/>

*Interface summary — status and addressing at a glance.*

</div>

<details>
<summary><b>📸 More verification screenshots</b></summary>

<br/>

<div align="center">

<img src="./Screeshots/03-Gateway_Routing_Table.png" width="680" alt="Gateway router routing table with default route"/>

*Gateway Router — routing table with default route toward the ISP.*

<img src="./Screeshots/04-ISP-Routing-Table.png" width="680" alt="ISP router routing table with static routes to both sites"/>

*ISP Router — static routes to both sites.*

<img src="./Screeshots/05-IT-Solution-Routing-Table.png" width="680" alt="IT Solution router routing table with default route"/>

*IT Solution Router — routing table with default route toward the ISP.*

<img src="./Screeshots/08-switch1-vlan.png" width="680" alt="Switch 1 VLAN brief output"/>

*Switch 1 — VLANs.*

<img src="./Screeshots/11-switch1-interface.png" width="680" alt="Switch 1 interface and trunk output"/>

*Switch 1 — interfaces / trunk.*

<img src="./Screeshots/09-switch2-vlan.png" width="680" alt="Switch 2 VLAN brief output"/>

*Switch 2 — VLANs.*

<img src="./Screeshots/12-switch2-interface.png" width="680" alt="Switch 2 interface and trunk output"/>

*Switch 2 — interfaces / trunk.*

<img src="./Screeshots/07-VoIP-Phone-Connection.png" width="680" alt="VoIP phone call connected between endpoints 2001 and 2002"/>

*VoIP call connected (extensions 2001 ↔ 2002).*

</div>

</details>

## 📂 Repository Structure

```text
├── configurations/     Router and switch configuration files
├── Docs/               IPv4 addressing and VLAN design document
├── Screeshots/         Topology and verification screenshots (numbered 01–12)
├── Topology/           Packet Tracer lab file (.pkt)
└── README.md
```

## ✅ Key Learning Outcomes

- [x] Enterprise network design and implementation
- [x] Cisco router and switch configuration
- [x] VLAN segmentation and inter-VLAN routing (Router-on-a-Stick)
- [x] IPv4 subnetting and route summarization
- [x] Point-to-point serial WAN connectivity
- [x] Static and default route configuration
- [x] Network verification and troubleshooting with Cisco IOS

## 🛠️ Lab Environment

| Item | Detail |
|---|---|
| Simulator | Cisco Packet Tracer |
| Routers | Cisco 2811, Cisco 4331 |
| Switches | Cisco 2960 |
| Routing | Static + default routing |
| Addressing | IPv4 |
| Switching | VLAN + IEEE 802.1Q trunking |

> [!NOTE]
> This project was built for educational purposes and CCNA-level networking practice in Cisco Packet Tracer. The WAN addresses are used in a simulated environment and do not represent an actual ISP-assigned public network.

---

<div align="center">

*Learn. Configure. Verify. Troubleshoot.*

**[Lakpa Sherpa](https://github.com/Lakpa510)** · Aspiring Network Engineer | IT Support Technician

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22C55E,55:0EA5E9,100:0B1220&height=100&section=footer" width="100%"/>

</div>
