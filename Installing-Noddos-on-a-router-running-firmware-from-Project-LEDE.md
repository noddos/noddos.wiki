# Finding out the prerequisite info
This procedure assumes you already have firmware version 17.01.0, 17.01.1 or 17.01.2 from Project LEDE running on your router. Older OpenWRT versions are not supported. You also need to know what build architecture and package architecture are used in your router. One way of finding out is go to the [web UI](http://192.168.1.1/) of your router, log in and write down the vendor and model number  from the System - Model table. Look that vendor and model up in the [Project LEDE Table of Hardware](https://lede-project.org/toh/start). When you've found the matching router, click all the way on the right of that row on 'view / edit data'. In the 'Data Entry' table, note the value for the 'Target' row, that's the build architecture. Also note down the value of 'Package Architecture' row.

Noddos is not very demanding on the CPU, it typically consumes about 1-2% CPU time. It does consume approximately 8-10MB of DRAM on 32-bit platforms. Additionally, because of all the software dependencies it has, it consumes about 8MB of disk space on your router.

# Downloading the software
You'll need to ssh in to the IP address (ie 192.168.1.1) of your router (e.g. using the [putty client](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)). Make sure you change the strings '<release>', '<arch>' and '<processor>' in the 'wget' command below with the values that you've previously identified (sample values: `17.01.2', 'mvebu')

    wget https://noddos.io/dist/lede/releases/<release>/arch/<buildarch>/packages/devel/libtins_v3.5-1_<processor>.ipk  
    wget https://noddos.io/dist/lede/releases/<release>/arch/<buildarch>/packages/devel/noddos_0.5.0-1_<processor>.ipk  
   
# Installing the software
Installing the software is now a snap:

    opkg install noddos_0.5.0_<processor>.ipk
   
You'll want to enable periodic downloads of Device Profiles so that your Noddos stays up to date with the latest updates of how to identify devices and what traffic restrictions should be applied. Simply add a crontab entry using your ssh client:

    crontab -e
        23 */3 * * * /usr/bin/getnoddosdeviceprofiles; if [ $? -gt 0 ]; then service noddos reload; fi

To help build a big device profile database, enable the anonymous upload of device data to the Noddos cloud using your ssh client:

    uci set noddos.@noddos[0].upload='1'
    uci commit
    service noddos restart

# Installing the web interface
In the near future, a package will be made available for the Noddos Luci interface. Until that time, you can install the web interface with this procedure: Download & copy the following files for the LUCI user interface:

* [clientdetails](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/htdocs/cgi-bin/clientdetails) -> /www/cgi-bin/clientdetails
* [clients.htm](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/view/noddos/clients.htm) -> /usr/lib/lua/luci/view/clients.htm
* [noddos.lua](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/model/cbi/noddos.lua) -> /usr/lib/lua/luci/model/cbi/noddos.lua
* [noddos.lua](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/controller/noddos.lua) -> /usr/lib/lua/luci/controller/noddos.lua
* [40_luci-noddos](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/root/etc/uci-defaults/40_luci-noddos) -> /etc/uci-defaults/40_luci-noddos

To make sure Luci picks up the menu and module changes, execute:

    uci set luci.ccache.enable=0
    uci commit luci

# Configuring Noddos
Go to the [Luci Noddos configuration page](https://192.168.1.1/cgi-bin/luci/admin/network/noddos) and whitelist the IP- or MAC addresses of the devices that you don't want monitored. Whitelisting them here will also make sure their data does not get uploaded to the Noddos cloud.

Also edit the LanInterfaces list in /etc/noddos/noddos.conf-base. You should put both physical LAN interfaces and bridge interfaces. For example, on a Linksys WRT 1200 AC, the entry would be ['eth0', 'br-lan']. Run 'service noddos restart' after editing this file.
    
# Backup section
I'm working on creating a OpenWRT/LEDE feed but don't have it working just yet. Here are the would-be instructions. Not much use to you but saves me for having to find them back once I've got the feed up and running :-)

# Adding the Noddos repo to your router
In this procedure, we add the Noddos_devel feed to the list of software repositories used by 'opkg', the software installation tool of Project LEDE. We'll also add the public key of the Noddos repo so that opkg can verify the digital signature of the software it downloads from that repo. You'll need to ssh in to the IP address (ie 192.168.1.1) of your router (e.g. using the [putty client](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)). Make sure you change the strings <release> and <arch> in the 'echo' command below with the values that you've previously identified (sample values: `17.01.2' and 'mvebu')

    cat >/tmp/noddos-sw-lededev.pub <<EOF
    untrusted comment: Noddos LEDE usign key
    RWQKNafrOP7gIhXrFFsABXwrYefxcnGiSBrRwT3mJpIgpdMJxn8vy1qe
    EOF

    opkg-key add /tmp/noddos-sw-lededev.pub
    grep -q 'Noddos_devel' /etc/opkg/customfeeds.conf || \
        echo 'src/gz Noddos_devel https://noddos.io/dist/lede/releases/<release>/arch/<arch>/packages/devel' \
        >> /etc/opkg/customfeeds.conf
    opkg update
