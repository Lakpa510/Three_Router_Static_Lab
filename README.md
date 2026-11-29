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

# Three-Router Static Routing Lab

A Cisco Packet Tracer lab demonstrating static routing between two LAN sites through an ISP router. The project includes VLAN-based LAN segmentation, WAN point-to-point links, an ISP loopback, and end-to-end connectivity testing.

## Project objectives

- Build a three-router topology with an ISP router between two sites.
- Divide LAN traffic into VLANs for data, VoIP, wired, and wireless networks.
- Configure IPv4 addressing and static routes.
- Verify connectivity between the LANs and the ISP loopback.
- Practise basic network troubleshooting and route verification.

## Topology

![Three-Router Static Routing Lab topology](topology.png)

**Path:** Gateway Router → ISP Router → IT Solution Router

The Gateway site has Data and VoIP VLANs. The IT Solution site has Wired and Wireless LANs. Both sites connect to the ISP router over separate `/30` WAN networks.

## Devices and interfaces

| Device | Role | Interface / connection |
|---|---|---|
| Gateway Router | Gateway site router | `S0/1/0` to ISP Router; LAN/VLAN interfaces as configured |
| ISP Router | WAN transit router | `S0/1/0` to Gateway Router; `S0/1/1` to IT Solution Router; `Loopback0` |
| IT Solution Router | IT Solution site router | `S0/1/1` to ISP Router; LAN/VLAN interfaces as configured |
| Access switches | Connect local end devices | Access ports and trunks as configured |
| End devices | PCs, VoIP phones, wireless clients, and other lab endpoints | Connected to the relevant site VLAN/LAN |

> Add the actual LAN-facing interface names (for example, physical interfaces or subinterfaces) after checking your Packet Tracer configuration.

## IP addressing plan

### LANs and VLANs

| Site | VLAN | Purpose | Network | Default gateway |
|---|---:|---|---|---|
| Gateway | 3 | VoIP | `192.168.0.0/24` | `192.168.0.1` |
| Gateway | 2 | Data | `192.168.1.0/24` | `192.168.1.1` |
| IT Solution | 2 | Wired LAN | `192.168.2.0/25` | `192.168.2.1` |
| IT Solution | 3 | Wireless LAN | `192.168.2.128/25` | `192.168.2.254` |

### WAN and loopback

| Device | Interface | IP address | Subnet mask | Network |
|---|---|---|---|---|
| Gateway Router | `S0/1/0` | `16.245.239.1` | `255.255.255.252` | `16.245.239.0/30` |
| ISP Router | `S0/1/0` | `16.245.239.2` | `255.255.255.252` | `16.245.239.0/30` |
| ISP Router | `S0/1/1` | `16.245.239.5` | `255.255.255.252` | `16.245.239.4/30` |
| IT Solution Router | `S0/1/1` | `16.245.239.6` | `255.255.255.252` | `16.245.239.4/30` |
| ISP Router | `Loopback0` | `1.1.1.1` | `255.255.255.255` | `1.1.1.1/32` |

## VLAN overview

| Site | VLAN | Purpose | Subnet |
|---|---:|---|---|
| Gateway | 2 | Data | `192.168.1.0/24` |
| Gateway | 3 | VoIP | `192.168.0.0/24` |
| IT Solution | 2 | Wired LAN | `192.168.2.0/25` |
| IT Solution | 3 | Wireless LAN | `192.168.2.128/25` |

Configure switch access ports for the appropriate VLANs. If a router-on-a-stick design is used, configure the switch-to-router link as a trunk and use matching router subinterfaces and VLAN IDs.

## Static routing overview

Static routes provide reachability between the site LANs through the ISP router:

- **Gateway Router:** routes to the IT Solution networks through the ISP Router at `16.245.239.2`.
- **IT Solution Router:** routes to the Gateway networks through the ISP Router at `16.245.239.5`.
- **ISP Router:** routes the Gateway LAN networks through `16.245.239.1` and the IT Solution LAN networks through `16.245.239.6`.
- The ISP `Loopback0` address (`1.1.1.1/32`) can be used as an additional reachability test.

The exact static-route commands depend on the LAN interfaces and routing choices used in the lab. Add your actual `ip route` commands or router configuration files here so the README matches the working project.

## Verification

Use these commands on the routers and switches to check the configuration:

```
```
show ip interface brief
show ip route
show running-config
show vlan brief
show interfaces trunk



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

