Please refer below document for the usage.\
[Usage](https://github.com/Netis/packet-agent/blob/master/USAGE.md)

Remarks: Make sure the firewall allows GRE packets to be sent to the target.
https://lartc.org/howto/lartc.tunnel.gre.html provides a way to check firewall allows GRE packets to be sent.
```bash
```bash
# Capture packet from NIC "eth0" and "eth1", encapsulate with GRE header and send to 172.16.1.201, and encapsulate with VNI1 and send to 172.16.1.202 
pktminerg "-i eth0 -k 12 -r 172.16.1.201" "-i eth1 -v1 12 -r 172.16.1.202"

# compare 2 pcap files
pcapcompare --lpcap /path/to/left_file.pcap --rpcap /path/to/right_file.pcap

# Capture packet from NIC "eth0" and save them to gredump_output.pcap
gredump -i eth0 -o /path/to/gredump_output.pcap

```
![packet agent's pktminerg : network capture use case](./img/use_case.png)


For more information on using these tools, please refer to this [document](./USAGE.md).

For docker usage, please refer to this [document](./DOCKER.md).

### Build from source.
You can also clone source from Github and build Netis Packet Agent in local, then check"/path/to/packet-agent/bin" to find all binary.
<br/>
For build precondition and steps, please refer to this [document](./BUILD.md).