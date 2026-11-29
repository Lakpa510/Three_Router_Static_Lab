# Three_Router_Static_Lab
Enterprise network lab using Cisco 2811, 4331 routers and Packet Tracer. Demonstrates VLAN segmentation, Router-on-a-Stick, IPv4 subnetting, serial WAN connectivity, static routing, route summarization, and end-to-end network troubleshooting.

🌐 Three Router Enterprise Network Lab

<p align="center">
<img src="https://img.shields.io/badge/Cisco-2811_Router-049FD9?logo=cisco&logoColor=white" />
<img src="https://img.shields.io/badge/Level-CCNA-blue" />
<img src="https://img.shields.io/badge/Simulator-Packet_Tracer-0086D1" />
<img src="https://img.shields.io/badge/Routing-Static_Routing-green" />
<img src="https://img.shields.io/badge/Network-IPv4-orange" />
</p>

<p align="center">
<b>A practical Cisco networking lab demonstrating enterprise network architecture, VLAN segmentation, router-on-a-stick, WAN connectivity, static routing, and end-to-end communication.</b>
</p>

📌 Project Overview

This project demonstrates the design, configuration, and implementation of a three-router enterprise network using Cisco 2811, 4331 routers in Cisco Packet Tracer.

<b>The network consists of three routers</b>:

<b>Gateway Router</b>: Provides connectivity for VoIP and Data networks.
<b>ISP Router</b>: Acts as the intermediate WAN router and provides a loopback interface for connectivity testing.
<b>IT Solution Router</b>: Provides connectivity for Wired LAN and Wireless LAN networks.

The project focuses on practical networking concepts relevant to CCNP Enterprise studies and real-world network engineering.

🎯 Project Objectives
Design a three-router enterprise network.
Implement IPv4 addressing and subnetting.
Configure VLAN-based network segmentation.
Implement Router-on-a-Stick architecture.
Configure IEEE 802.1Q trunking.
Establish point-to-point serial WAN connectivity.
Configure static and default routing.
Implement route summarization.
Verify end-to-end network connectivity.
Practice network troubleshooting using Cisco IOS commands.


⚙️ Technologies & Concepts
Technology	Implementation
IPv4	Addressing and subnetting
VLAN	Layer 2 segmentation
IEEE 802.1Q	VLAN trunking
Router-on-a-Stick	Inter-VLAN routing
Serial WAN	Point-to-point connectivity
Static Routing	Manual route configuration
Default Routing	Gateway of last resort
Route Summarization	Reduced routing entries
Loopback Interface	Connectivity testing
Cisco IOS	Router and switch configuration

📚 Learning Outcomes

Through this project, I practiced:

Enterprise network design and implementation.
Cisco router and switch configuration.
VLAN segmentation and inter-VLAN routing.
IPv4 subnetting and route summarization.
Point-to-point WAN connectivity.
Static and default route configuration.
Network verification and troubleshooting.


## Devices and interfaces

| Device | Role | Interface / connection |
|---|---|---|
| Gateway Router (2811)| Gateway site router | `S0/1/0` to ISP Router; LAN/VLAN interfaces as configured |
| ISP Router (4331)| WAN transit router | `S0/1/0` to Gateway Router; `S0/1/1` to IT Solution Router; `Loopback0` |
| IT Solution Router (4331) | IT Solution site router | `S0/1/1` to ISP Router; LAN/VLAN interfaces as configured |
| Access switches (2960) | Connect local end devices | Access ports and trunks as configured |
| End devices | PCs, VoIP phones, wireless clients, and other lab endpoints | Connected to the relevant site VLAN/LAN |


## IP addressing plan

### LANs and VLANs

| Site | VLAN | Purpose | Network | Default gateway |
|---|---:|---|---|---|
| Gateway (2811)| 3 | VoIP | `192.168.0.0/24` | `192.168.0.1` |
| Gateway (2811)| 2 | Data | `192.168.1.0/24` | `192.168.1.1` |
| IT Solution (4331)| 2 | Wired LAN | `192.168.2.0/25` | `192.168.2.1` |
| IT Solution (4331)| 3 | Wireless LAN | `192.168.2.128/25` | `192.168.2.254` |

### WAN and loopback

| Device | Interface | IP address | Subnet mask | Network |
|---|---|---|---|---|
| Gateway Router(2811) | `S0/1/0` | `16.245.239.1` | `255.255.255.252` | `16.245.239.0/30` |
| ISP Router(2811) | `S0/1/0` | `16.245.239.2` | `255.255.255.252` | `16.245.239.0/30` |
| ISP Router (4331)| `S0/1/1` | `16.245.239.5` | `255.255.255.252` | `16.245.239.4/30` |
| IT Solution Router (4331)| `S0/1/1` | `16.245.239.6` | `255.255.255.252` | `16.245.239.4/30` |
| ISP Router (4331) | `Loopback0` | `1.1.1.1` | `255.255.255.255` | `1.1.1.1/32` |

## VLAN overview

| Site | VLAN | Purpose | Subnet |
|---|---:|---|---|
| Gateway(2811) | 2 | Data | `192.168.1.0/24` |
| Gateway(2811) | 3 | VoIP | `192.168.0.0/24` |
| IT Solution (4331)| 2 | Wired LAN | `192.168.2.0/25` |
| IT Solution (4331)| 3 | Wireless LAN | `192.168.2.128/25` |


## Static routing overview

Static routes provide reachability between the site LANs through the ISP router:

- **Gateway Router(2811):** routes to the IT Solution networks through the ISP Router at `16.245.239.2`.
- **IT Solution Router(4331):** routes to the Gateway networks through the ISP Router at `16.245.239.5`.
- **ISP Router(4331):** routes the Gateway LAN networks through `16.245.239.1` and the IT Solution LAN networks through `16.245.239.6`.
- The ISP `Loopback0` address (`1.1.1.1/32`) can be used as an additional reachability test.

#Troubleshoot
1. show ip interface brief: <a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/10-interface.png">interface</a>

2. show ip route static: <a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/03-Gateway_Routing_Table.png">1. Gateway</a>
<a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/04-ISP-Routing-Table.png">2. ISP</a>
<a href="https://github.com/Lakpa510/Three-Router_Static_Lab/blob/main/Screeshots/05-IT_Solution-Routing-Table.png">3. IT_Solution</a>
3. ping (destination ip): <a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/06-ping-success-to-loopback.png">ping</a>
4. show vlan brief: <a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/08-switch1-vlan.png">1. switch1</a><a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/09-switch2-vlan.png">2. switch2</a>
5. show interface trunk: <a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/11-switch1-interface.png">1. switch1</a><a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/12-switch2-interface.png">2. switch2</a>
6. VoIP communication (endpoint number: 2001, 2002): <a href="https://github.com/Lakpa510/Three_Router_Static_Lab/blob/main/Screeshots/07-VoIP-Phone-Connection.png">voip connection</a>

##Route Summarization:

Static routing is configured on all three routers.
Route summarization is used to reduce the number of routing entries:
    • Gateway LAN summary: 192.168.0.0/23
    • IT Solution LAN summary: 192.168.2.0/24

🛠️ Lab Environment
Simulator: Cisco Packet Tracer
Router Model: Cisco 2811, 4331
Routing: Static Routing
Addressing: IPv4
Switching: VLAN and 802.1Q
Network Architecture: Three-Router Enterprise Topology

⚠️ Disclaimer

This project is developed for educational purposes and CCNA-level networking practice using Cisco Packet Tracer.

The WAN addresses are used in a simulated environment and do not represent an actual ISP-assigned public network deployment.

<p align="center">
<b>Network Engineering | Cisco | CCNA | Routing & Switching</b>
</p>

<p align="center">
<i>Learn. Configure. Verify. Troubleshoot.</i>
</p>

