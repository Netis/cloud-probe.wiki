# Features

### Vxlan Tunnel Forwarding (From Packet Agent v0.5.1)
#### Introduction

Virtual Extensible LAN (VXLAN) is a network virtualization technology that attempts to address the scalability problems associated with large cloud computing deployments. It uses a VLAN-like encapsulation technique to encapsulate OSI layer 2 Ethernet frames within layer 4 UDP datagrams, using 4789 as the default IANA-assigned destination UDP port number.

Packet Agent support capture pcap forwarding via VXLAN Tunnel to remote. Furthermore, you can set VXLAN VNI in command line params.

VXLAN VNI include ippair direction information at high 4 bits.

#### Useful Links

* [Virtual Extensible LAN](https://en.wikipedia.org/wiki/Virtual_Extensible_LAN)
* [RFC 7348](https://datatracker.ietf.org/doc/html/rfc7348), Virtual eXtensible Local Area Network (VXLAN)
### GRE Tunnel Forwarding (From Packet Agent v0.5.0)
#### Introduction
Generic Routing Encapsulation (GRE) is a tunneling protocol developed by Cisco Systems that can encapsulate a wide variety of network layer protocols inside virtual point-to-point links or point-to-multipoint links over an Internet Protocol network.

Packet Agent support capture pcap forwarding via GRE Tunnel to remote. Furthermore, you can set GRE key in command line params.

GRE key include ippair direction information at high 4 bits.

#### Useful Links
* [Generic Routing Encapsulation](https://en.wikipedia.org/wiki/Generic_Routing_Encapsulation)
* [RFC 2784](https://datatracker.ietf.org/doc/html/rfc2784), Generic Routing Encapsulation (GRE) (proposed standard, updated by RFC 2890)
* [RFC 2890](https://datatracker.ietf.org/doc/html/rfc2890)Key and Sequence Number Extensions to GRE (proposed standard)
* [RFC 2637](https://datatracker.ietf.org/doc/html/rfc2637)Point to Point Tunneling Protocol (informational)
