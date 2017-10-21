Installing Noddos on your router running Lede 17.01 (.0/.1/.2/.3) is now trivial. Log in to the [Luci web-page, navigate to the System menu and select Software](http://192.168.1.1/cgi-bin/luci/admin/system/packages). In the Download and Install box you enter 'lua-app-noddos' and click OK to install both Noddos and its Luci UI. 

Noddos is not very demanding on the CPU, it typically consumes about 1-2% CPU time. It does consume approximately 8-10MB of DRAM on 32-bit platforms. Additionally, because of all the software dependencies it has, it consumes about 8MB of disk space on your router.

You'll want to enable periodic downloads of Device Profiles so that your Noddos stays up to date with the latest updates of how to identify devices and what traffic restrictions should be applied. Simply add a crontab entry using your ssh client:

    crontab -e
        23 */3 * * * /usr/bin/getnoddosdeviceprofiles; if [ $? -gt 0 ]; then service noddos reload; fi

# Configuring Noddos
Go to the [Luci Noddos configuration page](https://192.168.1.1/cgi-bin/luci/admin/network/noddos) and whitelist the IP- or MAC addresses of the devices that you don't want monitored. Whitelisting them here will also make sure their data does not get uploaded to the Noddos cloud.

To contribute in building a big device profile database, enable the anonymous upload of device data to the Noddos cloud in the Luci Noddos configuration page.

Also edit the LanInterfaces list. You should put both physical LAN interfaces and bridge interfaces. For example, on a Linksys WRT 1200 AC, the entry would be ['eth0', 'br-lan'] and this is the default configuration. 

# Seeing the results
You can see the discovered clients under the [Luci Status -> Noddos Clients](http://192.168.1.1/cgi-bin/luci/admin/status/noddos) page. Expect to wait up to 5 minutes to find some clients, other clients may take a couple of hours to maybe even two days to discover. Noddos is configured to only report traffic violations by clients. To see any violations, look in your log files for 'Noddos-IPtables-LOG', `logread -e Noddos-IPtables-LOG`