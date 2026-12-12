## Project Overview
A simulated enterprise network infrastructure connecting three company locations:
- Riyadh – Headquarters (HQ)
- Jeddah – Branch 01
- Dammam – Branch 02

The network was designed and implemented using Cisco Packet Tracer to provide secure communication, network segmentation, redundancy, and centralized services across multiple sites.

## Network Topology
![Network Topology](Topology/Network-Topology.png)

## Technologies Implemented
- VLANs and Trunking
- Inter-VLAN Routing
- OSPF Routing
- Static and Default Routing
- HSRP Gateway Redundancy
- NAT and PAT
- Access Control Lists (ACLs)
- SSH Remote Management
- Port Security
- DHCP and DHCP Relay
- DNS
- NTP
- Syslog
- SNMP v2c
- CDP and LLDP

## Network Architecture
### Riyadh Headquarters
- Two Layer 3 Core Switches
- HSRP Gateway Redundancy
- Access Switches
- Data Center Services

### Jeddah Branch
- Branch Router
- Access Switches
- Departmental VLANs
- Wireless Access Point

### Dammam Branch
- Branch Router
- Access Switches
- Departmental VLANs
- Wireless Access Point

## Network Services
- DHCP Server: 10.10.60.10
- AD/DNS/NTP/Syslog Server: 10.10.60.11

## Testing and Validation
The following tests were performed:
- Interface Status Verification
- OSPF Neighbor and Routing Verification
- WAN and Inter-Branch Connectivity
- DHCP Address Assignment
- DNS Name Resolution
- NAT/PAT Translation Verification
- ACL Access Control Testing
- SSH Authentication and Access Restrictions
- Port Security Verification
- HSRP Active/Standby Verification
- HSRP Failover and Preemption Testing
- External Simulated Network Reachability

## Project Limitations
- IPsec Site-to-Site VPN was not implemented due to Packet Tracer IOS command limitations.
- DHCP Snooping was disabled after testing caused DHCP issues in this topology.
- SNMP agents were configured, but end-to-end monitoring was not tested because no SNMP manager was available.
- HSRP failover was directly tested on VLAN 10.

## Tools
- Cisco Packet Tracer

## Project Type
Hands-on Networking Lab / Portfolio Project
