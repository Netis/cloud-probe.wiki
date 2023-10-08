# Welcome to the packet Agent wiki!
[简体中文](https://github.com/Netis/packet-agent/wiki/%E6%AC%A2%E8%BF%8E%E6%9D%A5%E5%88%B0Packet-Agent%E7%9A%84%E7%BB%B4%E5%9F%BA)

***
Netis Packet Agent is an open source project to deal with such situation: it captures packets on Machine A but has to use them on Machine B. This case is very common when you try to monitor network traffic in the LAN but the infrastructure is incapable, for example

There is neither TAP nor SPAN device in a physical environment.
The Virtual Switch Flow Table does not support SPAN function in a virtualization environment.
Also, this project aims at developing a suite of low cost but high efficiency tools to survive the challenge above.

pktminerg is the very first one, which makes you easily capture packets from an NIC interface, encapsulate them with GRE(other tunnel protocols are going to be supported later) and send them to a remote machine for monitoring and analysis.

![](https://github.com/Netis/packet-agent/blob/master/img/pktminerg.png)

Besides, 3 useful tools are also provided.

**pcapcompare** is a utility for comparing 2 different pcap files.\
**gredump** is used for capturing GRE packet with filter, and save them to pcap file.\
**gredemo** is a demo app which is used to read packet from a pcap file and send them all to remote NIC. This can be only used when built from source code.
**ProbeDaemon** is a new added module from v0.7.0, which is responsible for the management of the pktminerg process. It can pull and kill pktminerg process and set the parameters of pktminerg in the command line. This module should work with CPM (Cloud Probe Manager)，which provides a user interface to set the strategies of pktminerg and can also display the statistis reported from pktminerg in graphs. You can contact Netis for the further support of CPM, or you can also develop your CPM.

### Documents and Tips
[How to get started?](https://github.com/Netis/packet-agent/wiki/How-to-get-started%3F)\
[Build requirement and steps](https://github.com/Netis/packet-agent/blob/master/BUILD.md)\
[Basic Usage](https://github.com/Netis/packet-agent/wiki/Basic-Usage)\
[Release information roadmap](https://github.com/Netis/packet-agent/blob/master/CHANGES.md)

### New Features
* [remove libpcap lib dependency](https://github.com/Netis/packet-agent/wiki/Features)
* [Support Daemonset capturing in k8s and KVM](https://github.com/Netis/packet-agent/wiki/Features)
* [Support auto-dection of network interface](https://github.com/Netis/packet-agent/wiki/Features)
* [Support multi-interface capturing](https://github.com/Netis/packet-agent/wiki/Features)
* [Support auto-detction of the direction with mac](https://github.com/Netis/packet-agent/wiki/Features)
* [Support MPLS encapsulate for ZMQ ](https://github.com/Netis/packet-agent/wiki/Features)
* [ Support log module](https://github.com/Netis/packet-agent/wiki/Features)
* [Support VXLAN port configurable](https://github.com/Netis/packet-agent/wiki/Features)
* [support Windows ](https://github.com/Netis/packet-agent/wiki/Features)
* [support parameter ”--slice“ ](https://github.com/Netis/packet-agent/wiki/Features)
* [support capturing packets from multiple ](https://github.com/Netis/packet-agent/wiki/Features)
* [support the parameter "--dir"](https://github.com/Netis/packet-agent/wiki/Features)
* [support the wildcard in the parameter "--expression"](https://github.com/Netis/packet-agent/wiki/Features)
* [support the limit of transferring packets](https://github.com/Netis/packet-agent/wiki/Features)
* [ZeroMQ support](https://github.com/Netis/packet-agent/wiki/Features)
* [File mode](https://github.com/Netis/packet-agent/wiki/Features)
* [Packets with VLAN header](https://github.com/Netis/packet-agent/wiki/Features)
* [Vxlan Tunnel Forwarding](https://github.com/Netis/packet-agent/wiki/Features#vxlan-tunnel-forwarding-from-packet-agent-v051)
* [GRE Tunnel Forwarding](https://github.com/Netis/packet-agent/wiki/Features#gre-tunnel-forwarding-from-packet-agent-v050)

### Contributing
Fork the project and send pull requests. We welcome pull requests from members of all open source community.

### License
Copyright (c) 2018 - 2020 Netis.<br/>
The content of this repository bound by the following licenses:
- The computer software is licensed under the [BSD-3-Clause](./LICENSE.md).

### Contact info
* You can E-mail to [developer@netis.com](mailto:developer@netis.com).
* You can also report issues and suggestions via [GitHub issues](https://github.com/Netis/packet-agent/issues).



