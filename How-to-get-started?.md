### Installation

#### CentOS 7/8 and RedHat 7
1. Install wget
```bash
yum install wget
```

2. Download and install the RPM package. Find the latest package from [Releases Page](https://github.com/Netis/packet-agent/releases).
```bash
wget https://github.com/Netis/packet-agent/releases/download/v0.6.0/netis-packet-agent-0.6.0.x86_64_centos.rpm
rpm -ivh netis-packet-agent-0.6.0.x86_64_centos.rpm
```

#### SUSE 12
1. Download and install the RPM package. Find the latest package from [Releases Page](https://github.com/Netis/packet-agent/releases).
```bash
wget https://github.com/Netis/packet-agent/releases/download/v0.6.0/netis-packet-agent-0.6.0.x86_64_suse.rpm
rpm -ivh netis-packet-agent-0.6.0.x86_64_suse.rpm
```


#### Ubuntu 18.04LTS
1. Install libpcap and wget
```bash
sudo apt-get install libpcap-dev wget
```

2. Download and install the DEB package. Find the latest package from [Releases Page](https://github.com/Netis/packet-agent/releases).
```bash
wget https://github.com/Netis/packet-agent/releases/download/v0.6.0/netis-packet-agent-0.6.0_amd64.deb
sudo dpkg -i netis-packet-agent-0.6.0_amd64.deb
```

Remarks: If it encounter a library dependency error when install from rpm, you should install boost_1_59_0 or later. If this also can't work, you can build and run from source.

Remarks: Now only support CentOS 6/7, RedHat 7, SUSE 12, Ubuntu 18.04 LTS.

#### Windows 2019 server x64
1. Download the package for win. Find the latest package from [Releases Page](https://github.com/Netis/packet-agent/releases).
2. install npcap from the zip file.
3. Extract pktminerg and other utilities from zip,  and run it in cmd in Administrator Mode.
Use example:
```
    C:\> pktminerg.exe "-i Ethernet -r 172.24.103.201" 
```
