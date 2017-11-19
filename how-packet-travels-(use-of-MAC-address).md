**article 1**
Understanding routing requires a fundamental understanding of switching. Whereas routing occurs at network layer (L3) where IP addresses are concerned and switching occurs at the data-link layer (L2) where MAC addresses exist, the source device needing a packet to be routed to a different network (or subnet) will send the packet to its default gateway [IP address]. We won't concern ourselves with how the gateway address gets assigned. The destination address is known to the source usually via DNS (which we won't cover either), so we can focus on the OP's question. A key point to routing is that the source IP and gateway IP are on the same network which uses switching.

The open ports discovered on the router via nmap are used only when sending packets destined to the router (i.e., sent to one of the router's own IP addresses) such as telnet'ing to tcp/23 or when another router speaks BGP to it on tcp/179. The router is mostly handling packets sent through (transit) which are not addressed to it by IP. The ports are transport layer (L4) TCP or UDP ports on top of IP (L3).

To route (IP addresses), you need to switch (via MAC addresses)
So you need the MAC address of the gateway (router). Using the ARP protocol at L2, your source device will craft a packet seeking the MAC address of the gateway IP address. This ARP packet contains the its source IP and MAC address along with the IP address of the gateway with a placeholder for the unknown MAC address. The router recognizes the ARP request matches one of its own IP addresses and sends an ARP reply to the source device with the gateway MAC address. The source is now able to send packets to the distant IP address through the router. See Reason for both a MAC and an IP address.

Example:

Source IP: 1.1.1.2 (/24)
Source MAC: 11:11:11:22:22:22
Destination IP: 3.4.5.6
Destination MAC: We don't ever need this... (left as an exercise for the reader on why)
Gateway IP: 1.1.1.1
Gateway MAC: 11:11:11:11:11:11
Source IP 1.1.1.2 wants to send packet to destination IP 3.4.5.6.
Source ARPs for MAC address of 1.1.1.1 (gateway).
Router receives ARP and responds with its 11:11:11:11:11:11 MAC.
Source sends Ethernet frame to destination MAC 11:11:11:11:11:11 (router) with destination IP 3.4.5.6.
Router receives ingress Ethernet frame addressed to its MAC.
Router looks up destination IP 3.4.5.6 in its route table to determine which egress interface to use.
Router sends packet to next hop after rewriting source MAC with its own MAC of the egress interface and the destination MAC of the next hop.
Another key point here is that the router also needs to do L2 switching and ARP for the MAC address of the next hop to move the packet along, and this routing/switching one-two combo continues along the hops until the destination IP is reached.

**article 2**
Like an IP address is used at the IP level (layer 3), a MAC address is used at the MAC level (layer 2), i.e. Ethernet, Wi-Fi, etc.

When you send a packet to a host, your computer does the following:

It checks if the host is on one of the directly connected networks (your local LAN, in general).
If it is, it uses ARP to map the IP to a MAC address (either via the ARP cache, or by broadcasting an ARP request on the network). This way, it'll find the destination MAC address to put in the frame.
If it isn't, it'll use the routing table to find where to send the packet (usually your default gateway, i.e. your router). Likewise, it'll use ARP to find the MAC address of said gateway (in most cases this will be in cache). It'll then use this as the destination MAC address.
The source MAC address will be that of your computer.

If the packet is delivered to a host on your local network, that's the end of the story. If it's delivered to a router, then the process starts again, with new source and destination MAC addresses on each "hop" that requires any (point-to-point links don't, obviously).

MAC addresses are needed for Layer 2 switches to be able to correctly forward frames to the right ports without having to know anything about Layer 3 (IP) addresses or anything like that. This is what makes switches designed decades ago able to correctly forward IPv6 frames, or any other Layer 3 protocol you might come up with, as long as it's correctly framed with appropriate MAC addresses.