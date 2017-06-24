### Modules
* AF_PACKET: supports DNS queries and will support DHCP transactions
* DNSMASQ: reads logs of dnsmasq for dns queries and dhcp transactions
* Conntrack: reads IP flows from /proc/net/nf_conntrack if available or alternatively uses NFCT APIs 
* SsdpServer: reads UPNP SSDP messages

### Platforms:

**Lede 17.01.2**
* AF_PACKET results in failing checksums so dnsmasq log file must be used.
* For DHCP logs, udhcpd must be uninstalled, meaning IPv6 routers can't be cascaded
* /proc/net/nf_conntrack available and should be used as epoll on NFCT file handle results in many event errors

**Ubuntu 17.04**
* AF_PACKET in ETH_P_ALL modes results in many incomplete packets with invalid TCP checksums but eventually we get packets that are valid. This is the mode that should be used
* AF_PACKET in ETH_P_IP mode only shows incoming packets so can't be used without losing the ability to match answers to queries
* No /proc/net/nf_conntrack available so epoll on NFCT file handle should be used


