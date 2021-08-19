# Features

### Vxlan Tunnel Forwarding (From Packet Agent v0.5.1)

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
