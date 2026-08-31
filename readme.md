Cisco Router Configuration & Small Network Troubleshooting

A Cisco Packet Tracer practical focused on fundamental router configuration, small network administration, IP addressing and troubleshooting network connectivity.

This practical was completed during my networking coursework as part of my early hands-on development with Cisco IOS. The exercise focused not only on configuring a router, but also on understanding why network devices that appear to be physically connected may still be unable to communicate.

Objective

The objective of this practical was to develop an understanding of:

Basic Cisco router configuration
Router interface configuration
IPv4 addressing and subnetting
Connecting multiple IP networks through a router
PC network configuration
Default gateways
Basic network administration
Troubleshooting connectivity problems
Identifying configuration issues that prevent communication
Network Topology

The topology consists of:

1 × Cisco 1941 router
1 × Cisco 2960-24TT switch
2 × PCs
Two separate IP networks
PC0
 |
 |
Switch0
 |
 |
Router0
 |
 |
PC1

The router provides Layer 3 connectivity between the two networks.

IP Network Design

The router was configured with two GigabitEthernet interfaces belonging to different IPv4 networks.

Device	Interface	IP Address	Subnet Mask
Router0	GigabitEthernet0/0	172.16.0.1	255.255.255.0
Router0	GigabitEthernet0/1	192.168.1.1	255.255.255.0

This creates two separate /24 networks:

172.16.0.0/24
192.168.1.0/24

The router serves as the gateway between these networks.

Technologies and Tools
Cisco Packet Tracer
Cisco IOS
Cisco 1941 Router
Cisco Catalyst 2960 Switch
IPv4
Ethernet networking
Router Configuration
Hostname

The router was assigned a hostname:

hostname R!

This demonstrated basic device identification and configuration through Cisco IOS.

GigabitEthernet 0/0

The first router interface was configured for the 172.16.0.0/24 network:

interface GigabitEthernet0/0
 ip address 172.16.0.1 255.255.255.0
GigabitEthernet 0/1

The second router interface was configured for the 192.168.1.0/24 network:

interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0

Together, these interfaces allow the router to directly connect the two IP networks.

Router Access Configuration

Basic administrative access was also configured.

Privileged EXEC Password
enable password cisco
VTY Access

The VTY lines were configured to require login:

line vty 0 4
 login

These configurations provided practical experience with basic router administration and access control.

Note: The credentials shown in this lab were used for academic practice in Cisco Packet Tracer and are not suitable for a production environment.

Connectivity Troubleshooting

A major focus of this practical was understanding that a physical connection does not automatically guarantee network communication.

Troubleshooting required considering multiple layers of configuration.

PC Configuration

The PCs needed appropriate:

IP addresses
Subnet masks
Default gateways

The intended gateway for each PC would correspond to the router interface on its local network.

For example:

172.16.0.x
Gateway: 172.16.0.1

and:

192.168.1.x
Gateway: 192.168.1.1

The exact PC addresses used in the original practical are not documented in the available screenshots.

Router Configuration

The router interfaces needed appropriate:

IP addresses
Subnet masks
Interface status

Incorrect addressing or an administratively down interface could prevent communication even when the physical topology was correctly connected.

Network Troubleshooting Approach

The practical reinforced a systematic approach to diagnosing connectivity problems.

Potential causes included:

Incorrect PC IP address
Incorrect subnet mask
Incorrect default gateway
Incorrect router interface addressing
Router interface being administratively down
Incorrect physical connections
Devices being placed in incompatible IP networks
Incorrect or incomplete device configuration
Key Concepts Practised

This practical provided hands-on experience with:

Cisco IOS CLI
Router configuration
Interface configuration
IPv4 addressing
/24 subnetting
Default gateways
Layer 3 connectivity
Basic router administration
VTY configuration
Network troubleshooting
Diagnosing configuration-related connectivity failures
What I Learned

This practical helped establish an important networking concept: devices being physically connected is only the first step toward communication.

Successful communication depends on the correct interaction between the physical topology, Layer 2 connectivity, IP addressing, subnetting, router interfaces and host configuration.

Working through connectivity problems also introduced a more systematic troubleshooting mindset: rather than assuming that a failed connection indicates a single problem, each part of the network configuration needs to be checked individually.

This exercise therefore served as an early foundation for later work involving routing, VLANs, network services and larger network designs.

Project Files

The repository contains the original Cisco Packet Tracer project:

cisco-router-configuration-and-network-troubleshooting.pkt

The .pkt file can be opened using Cisco Packet Tracer to inspect the topology and device configurations.

Screenshots of the topology and router configuration are also included for reference.

Practical Context

This exercise was completed as part of my networking coursework at the University of Eswatini.

It represents an early stage of my practical networking development, following introductory switch configuration exercises and preceding more advanced networking laboratories.

Author

Menzisi Dlamini

BSc Information Technology Graduate
University of Eswatini
