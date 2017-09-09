Noddos uses DNS data for a number of purposes:
* To identify devices by matching DNS queries of a devices with any DNS matching rules in the Device Profiles database
* To report traffic flows: instead of reporting traffic flows based on IP addresses, Noddos looks to see if there are one or more DNS records that resolve in to that IP address
* to restrict traffic for a device to only those IP address that a DNS record resolves to
* for validating that incoming DNS answers are in response to queries that were sent out

Noddos learns about DNS Resource Records by snooping packets from interfaces specified as Lan or Wan interfaces in its configuration files. It parses these packets and stores the data. The data is stored in multiple memory structures to maximize performance when finding IP addresses for FQDNs or vice versa.

A closer look at the data structures:
* Class DnsCnameCache used by the HostCache class: stores CNAMEs for FQDNs. A CNAME for an FQDN can itself have CNAME record so lookups typically have to be recursive. There are methods to lookup a CNAME for an FQDN and to find the FQDN of a CNAME. It is implemented as twos map for quick lookups both from FQDN to CNAME and from CNAME to FQDN.
* Class DnsIpCache used by the HostCache class: stores A and AAAA records for FQDNs. It stores both forward (FQDN to A/AAAA) and reverse (A/AAAA to FQDN) mappings in maps for quick lookups
* DnsHostCache, used by Host class: Stores FQDNs for which the host has performed DNS queries.
* DnsQueryCache, used by HostCache class: This is a short-lived cache where the DNS query IDs of DNS requests is stored so that we can verify that incoming answers are always in response to an outgoing query. Query IDs are only added for DNS packets received from an interface listed as Lan interface in noddos.conf for packets that do not contain 'Answers' or `Additional Answers'
* FqdnDeviceProfileMap: track which FQDNs are allowed by the AllowedEndpoints of each DeviceProfile. So every time we snoop a DNS answer for one of these FQDNs, we can lookup the DeviceProfiles for which we need to update the IPsets referenced in the iptable rules that specify allowed destinations for outgoing traffic

