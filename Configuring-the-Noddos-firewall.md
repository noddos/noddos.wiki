The Noddos client configuration file (Default: /etc/noddos/noddos.conf) is a JSON file with the configuration settings.

__DeviceProfilesFile__: The file with the list of device profiles for matching hosts against. This file is saved to this location by the shell script that downloads the file from the cloud and checks its signature. Default: /var/lib/noddos/DeviceProfiles.json

__MatchFile__: Noddos will write all current matched devices to this file after receiving a SIGTERM signal. At startup, Noddos will read this file to have an initial list of matched devices. Default: /var/lib/noddos/DeviceMatches.json on Linux systems and /etc/noddos/DeviceMatches.json on routers with Lede firmware

__DumpFile__: Noddos will write all informaiton it has on devices to this file after received a SIGUSR1 signal. Default /var/lib/noddos/DeviceDump.json on Linux systems and /tmp/Devicedump.json on routers with Lede firmware

__DnsCacheFile__: Noddos will write all cached DNS data to this file after received a SIGUSR1 signal or at program exit. Default /var/lib/noddos/DnsCache.json.

__ClientApiCertFile__: certificate for key used to authenticate against Noddos API. Default: /etc/noddos/noddosapiclient.pem

__ClientApiKeyFile__: Key used to authenticate against Noddos API. Default: /etc/noddos/noddosapiclient.key

__SignatureCertFile__: certificate used to validate the digital signature for the DeviceProfiles.json file. This setting is not used by Noddos itself but by the shell script that downloads the DeviceProfiles.json file from the cloud. Default: /etc/noddos/noddossignaturecert.pem

__FirewallRulesFile__: location of file where Noddos will save the firewall rules for the NODDOS chain. Noddos will then execute the iptables-restore command to update the NODDOS chain in the filter table of iptables. Default: /var/lib/noddos/iptables.rules

__FirewallBlockTraffic__: Boolean that specifies whether firewall rules should block (true) certain traffic or whether it should just log (false) violations. As Noddos is still pre-release software, blocking traffic may impact the functioning of your devices and is thus not adviced. Default: false

__PidFile__: Location for file with the pid of the noddos client.  Default: /var/lib/noddos/noddos.pid

__UploadMode__: If and how Noddos uploads data: Possible values: None or Anonymous.

__WhitelistedMacAddresses__: list of ethernet MAC addresses that that should not have any data uploaded to the cloud. Default: empty list of strings

__WhitelistedIpv4Addresses__: list of IPv4 addresses that that should not have any data uploaded to the cloud. This should contain the loopback address and typically the LAN IP address of the router/home-gateway. Default: empty list of strings

__WhitelistedIpv6Addresses__: list of IPv6 addresses that that should not have any data uploaded to the cloud. This should contain the loopback address and typically the LAN IP address of the router/home-gateway. Default: empty list of strings

__ReportTrafficToRfc1918__: should traffic to RFC1918 IP addresses be uploaded to the traffic stats API or not. There is currently no equivalent for IPv6 addresses. Default: false

__WanInterfaces__: Interfaces on which Noddos should accept DNS answers. Default: empty list causes Noddos to discard all DNS answers, so one or more values should be provided for DNS snooping to work.

__LanInterfaces__: Interfaces on which Noddos should listen for DNS messages without answers. Noddos only performs ARP requests on these interfaces. Currently unimplemented but planned: Noddos will only listen to SSDP/mDNS/WS-Discovery multicast on these interfaces. Default: empty list, which means Noddos will discard DNS queries so one or more values should be provided for DNS snooping to work.

__WsDiscoveryProbeInterval__: Interval between sending of WS-Discovery probes. Setting it to 0 disables sending probes. Default: 3600 seconds

__TrafficReportInterval__: Interval between uploads of traffic stats for matched devices. To disable upload of traffic uploads, set this value to 0. Default: 3600 seconds

__DeviceReportInterval__: Interval between uploads of data on unmatched devices. To disable upload of device reports, set this value to 0. Default: 14400 seconds

__ExpireHost__: Cached Host records will be deleted if no traffic is seen from them based on this setting. Default: 90 days

__DebugHostCache__: Enable debugging output for the HostCache and Host classes, if debugging is enabled through the command line. Default: false

__DebugFlowTrack__: Enable debugging output for the FlowTrack class implementing Netfilter::Conntrack, if debugging is enabled through the command line. Default: false

__DebugSSdp__: Enable debugging output for the SsdpServer class, if debugging is enabled through the command line. Default: false

__DebugWsDiscovery__: Enable debugging output for the WS-Discovery class, if debugging is enabled through the command line. Default: false

__DebugMdns__: Enable debugging output for the mDNS class, if debugging is enabled through the command line. Default: false

__DebugPacketSnoop__: Enable debugging output for the PacketSnoop and TcpSnoop classes used for snooping DHCP and DNS traffic, if debugging is enabled through the command line. Default: false

__ListenIpAddresses__:

__ListenInterfaces__:

__ExpireHost__: Hosts last seen more than this many seconds will be deleted from the database. Default: 604800

