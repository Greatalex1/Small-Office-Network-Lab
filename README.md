# Small-Office-Network-Lab

## Overview
A comprehensive small office network topology built in Cisco Packet Tracer, featuring a central router connected to an access switch with multiple endpoints including workstations, a printer, and a laptop.

## Topology Details

### Core Device: Router0 (Cisco 2911)
- Acts as the network gateway
- Provides routing between subnets
- Can perform NAT/PAT for internet connectivity
- Interface Gig0/2 connects to Laptop0

### Access Layer: Switch0 (Generic Switch-PT)
- 24+ ports for endpoint connectivity
- Provides Layer 2 switching
- Connected devices:
  - Port Fa0/1: Uplink to Router0
  - Port Fa1/1: Printer0
  - Port Fa2/1: PC0
  - Port Fa3/1: PC1

### End Devices
- **Laptop0**: Mobile user endpoint (direct router connection)
- **Printer0**: Network-shared printing device
- **PC0 & PC1**: Desktop workstations for users

## Network Design Features
- Hierarchical design (router + switch)
- Centralized printer sharing
- Segmented device connectivity
- Scalable for additional devices
- Realistic small office setup

## Learning Objectives
This lab is designed to practice:

### Basic Configuration
- Device hostnames and banners
- Interface IP addressing
- Enabling interfaces (no shutdown)
- Password security (console, VTY, enable)

### Routing & Connectivity
- Static route configuration
- Default gateway setup
- Inter-VLAN routing (if VLANs configured)
- OSPF or EIGRP implementation

### Services & Features
- DHCP server configuration
- DNS services
- Printer sharing/network printing
- Access control lists (ACLs)
- Port security on switch ports
- SSH configuration for remote management

### Troubleshooting
- Ping and traceroute tests
- Interface status verification
- Routing table analysis
- ARP table inspection

## Suggested IP Addressing Scheme

| Device | Interface | IP Address | Subnet Mask | Gateway |
|--------|-----------|------------|-------------|---------|
| Router0 | Gig0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router0 | Gig0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| Router0 | Gig0/2 | 192.168.3.1 | 255.255.255.0 | N/A |
| Laptop0 | Wireless | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| PC0 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| Printer0 | Fa0 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |

## Quick Configuration Guide

### Router0 Basic Setup
