[English](https://github.com/Netis/packet-agent/wiki)

### 什么是Netis Packet Agent?
Netis Packet Agent是一个用于解决如下问题的开源项目：设备A上抓取的数据包，之后在设备B上使用分析。在很多时候，当你希望监控网络的流量，但是并没有可用的设备，例如：
- 物理环境中不存在[TAP](https://en.wikipedia.org/wiki/Network_tap)和[SPAN](http://docwiki.cisco.com/wiki/Internetworking_Terms:_Switched_Port_Analyzer_(SPAN))设备。
- 虚拟环境中，Virtual Switch [Flow Table](https://wiki.openstack.org/wiki/Ovs-flow-logic)不支持SPAN功能。

因此，该项目提供一套低开销但是高性能的抓包工具，用于应对上述困难。
- **pktminerg**是第一个发布的工具。该工具可以轻松地在网卡上抓数据包，用GRE头进行封装并发送到远端的设备，来进行数据包监控和分析。

![packet agent's pktminerg capture traffic flow via GRE/Cloud](https://github.com/Netis/packet-agent/blob/master/img/pktminerg.png)

此外，还有另外4个工具：
- **pcapcompare**用于比较两个pcap文件
- **gredump**根据特定的过滤规则抓取GRE数据包，并存储为pcap文件。
- **gredemo**是一个demo应用程序，可以从pcap文件读取数据包，然后把它们发送到远端网卡。这个程序只能通过源代码编译生成。
- **probeDaemon**是pktminerg的管理程序（从v0.7.0）.它可以拉起和停止pktminerg,并且设定命令行的参数。该模块需要和CPM（Cloud Probe Mananger）.CPM提供了用户界面，可以对pktminerg的策略进行配置，同时还可以图形化显示pktminerg上报的统计数据。您可以联系Netis获取关于CPM的进一步支持，或者可以开发自己的CPM。

### 文档
[安装](https://github.com/Netis/packet-agent/wiki/%E5%AE%89%E8%A3%85)  
[使用](https://github.com/Netis/packet-agent/wiki/%E4%BD%BF%E7%94%A8)  
[Packet-Agent 云平台性能评测](https://github.com/Netis/packet-agent/blob/master/docs/Packet-Agent%E6%80%A7%E8%83%BD%E8%AF%84%E6%B5%8B.md)（仅中文版）  
[Packet-Agent libpcap 缓存与最大支持流量评测](https://github.com/Netis/packet-agent/blob/master/docs/%E4%BA%91%E7%8E%AF%E5%A2%83%E7%BD%91%E7%BB%9C%E6%95%B0%E6%8D%AE%E9%95%9C%E5%83%8F%E9%87%87%E9%9B%86%E6%96%B9%E6%A1%88%E4%BB%8B%E7%BB%8D%E4%B8%8E%E5%AF%B9%E6%AF%94.md)（仅中文版）  

### 新的功能
*  [增加probeDaemon模块 ](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [去掉libpcap依赖 ](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [在K8S和KVM环境中，支持Daemonset采集方式](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [支持自动检测网卡状态](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [支持多网卡采集](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [利用mac自动检测消息方向](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [支持在ZMQ传输时采用MPLS封装 ](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [log 模块](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [vxlan端口可配](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [支持 Windows 平台](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [支持参数"--slice"](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [支持多网卡采集](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [参数“--dir”支持方向判定](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [参数“--dir”支持方向判定](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [参数“--expression”设置网卡名称](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [限制转发速率](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
*  [存储数据包](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
* [带VLAN头数据包转发](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7)
* [Vxlan隧道流量转发](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7#vxlan%E9%9A%A7%E9%81%93%E8%BD%AC%E5%8F%91-v051%E8%B5%B7)
* [GRE隧道流量转发](https://github.com/Netis/packet-agent/wiki/%E6%96%B0%E7%89%B9%E6%80%A7#gre%E9%9A%A7%E9%81%93%E8%BD%AC%E5%8F%91-v050%E8%B5%B7)

### 贡献
您可以fork本项目并提交Pull Request。我们欢迎所有开源社区的同学提交自己的贡献。

### 许可证
Copyright (c) 2018 - 2020 Netis.<br/>
本项目库遵循下列许可证：
- [BSD-3-Clause](./LICENSE.md).

### 联系方式
* 您可以给我们发邮件到[developer@netis.com](mailto:developer@netis.com)。
* 您也可以在[GitHub issues](https://github.com/Netis/packet-agent/issues)直接报告问题和建议。
