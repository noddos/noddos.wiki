### Modules
* AF_PACKET: supports DNS queries and DHCP transactions
* Mdns: supports mDNS and parsing of DNS-SD TXT RRs
* WS-Discovery: limted support for WS-Discovery, send probes and parse XAddrs and Types fields
* Netfilter Conntrack: reads IP flows from /proc/net/nf_conntrack if available or alternatively uses NFCT APIs 
* SsdpServer: reads UPNP SSDP messages


### Platforms:

**Lede 17.01.2**
* Approx 9MB of DRAM used, could be further reduced by tweaking the AF_PACKET_MMAP shared memory
* CPU usage 1-2% on Linksys WRT1200AC

**Ubuntu 17.04**
* Approx 13MB of DRAM used

