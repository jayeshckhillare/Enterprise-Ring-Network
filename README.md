# Enterprise-Ring-Network
Enterprise Ring Network Design using Cisco Packet Tracer 
# Project Overview 
Designed and configured a six-department Enterprise Ring Network using Cisco Pocket Tracer.

## Network Topology 

![Enterprise Ring Network](Enterprise-Ring-Topology.png.png) 

## Network Components 
- 6 Cisco 2911 Routers
- 6 cisco 2960 Switches
- 15 PCs
- 3 Servers

## Department-wise IP Addressing 
| Department | Network | Gateway |
|---|---|---|
| Head Office | 192.168.20.0/24 | 192.168.10.1 |
| IT Department | 192.168.20.0/24 | 192.168.20.1 |
| HR Department | 192.168.20.0/24 | 192.168.30.1 |
| Accounts | 192.168.20.1/24 |192.168.40.1 |
| Branch Office 1 | 192.168.20.0/24 | 192.168.50.1 |
| Branch Office 2 | 192.168.20.0/24 |192.168.60.1 |

## WAN Addressing 
| WAN Link | Network |
|---|---|
| Router 1 - Router 2 | 10.0.12.0/30 |
| Router 2 - Router 3 | 10.0.23.0/30 |
| Router 3 - Router 6 | 10.0.36.0/30 |
| Router 6 - Router 5 | 10.0.56.0/30 |
| Router 5 - Router 4 | 10.0.45.0/30 |
| Router 4 - Router 1 | 10.0.14.0/30 |


## Technologies Used 
- Cisco Packet Tracer
- IPv4 Addressing
- Subnetting
- Static Routing
- LAN and WAN
- Network Troubleshooting

## Testing
- Router-to-Router WAN Connectivity
- PC-to-PC End-to-End Ping
- Pc-to-Server Connectivity
- Gateway Connectivity

## Project Files 
- Ring Topology.pkt - Packet Tracer Project File
- Enterprise-Ring-Topology.png.png - Network Screenshoot

## Author 
Jayesh Khillare 
