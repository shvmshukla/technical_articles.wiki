Like an IP address is used at the IP level (layer 3), a MAC address is used at the MAC level (layer 2), i.e. Ethernet, Wi-Fi, etc.

When you send a packet to a host, your computer does the following:

It checks if the host is on one of the directly connected networks (your local LAN, in general).
If it is, it uses ARP to map the IP to a MAC address (either via the ARP cache, or by broadcasting an ARP request on the network). This way, it'll find the destination MAC address to put in the frame.
If it isn't, it'll use the routing table to find where to send the packet (usually your default gateway, i.e. your router). Likewise, it'll use ARP to find the MAC address of said gateway (in most cases this will be in cache). It'll then use this as the destination MAC address.
The source MAC address will be that of your computer.

If the packet is delivered to a host on your local network, that's the end of the story. If it's delivered to a router, then the process starts again, with new source and destination MAC addresses on each "hop" that requires any (point-to-point links don't, obviously).

MAC addresses are needed for Layer 2 switches to be able to correctly forward frames to the right ports without having to know anything about Layer 3 (IP) addresses or anything like that. This is what makes switches designed decades ago able to correctly forward IPv6 frames, or any other Layer 3 protocol you might come up with, as long as it's correctly framed with appropriate MAC addresses.