Installing Noddos on your router running Lede 17.01 (.0/.1/.2/.3) is now trivial. Log in to the [Luci web-page, navigate to the System menu and select Software](http://192.168.1.1/cgi-bin/luci/admin/system/packages). In the Download and Install box you enter 'noddos' and click OK.

Noddos is not very demanding on the CPU, it typically consumes about 1-2% CPU time. It does consume approximately 8-10MB of DRAM on 32-bit platforms. Additionally, because of all the software dependencies it has, it consumes about 8MB of disk space on your router.

You'll want to enable periodic downloads of Device Profiles so that your Noddos stays up to date with the latest updates of how to identify devices and what traffic restrictions should be applied. Simply add a crontab entry using your ssh client:

    crontab -e
        23 */3 * * * /usr/bin/getnoddosdeviceprofiles; if [ $? -gt 0 ]; then service noddos reload; fi

To help build a big device profile database, enable the anonymous upload of device data to the Noddos cloud using your ssh client:

    uci set noddos.@noddos[0].upload='1'
    uci commit
    service noddos restart

# Installing the web interface
Download & copy the following files for the LUCI user interface to your router:

* [clientdetails](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/htdocs/cgi-bin/clientdetails) -> /www/cgi-bin/clientdetails
* [clients.htm](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/view/noddos/clients.htm) -> /usr/lib/lua/luci/view/noddos/clients.htm
* [noddos.lua](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/model/cbi/noddos.lua) -> /usr/lib/lua/luci/model/cbi/noddos.lua
* [noddos.lua](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/controller/noddos.lua) -> /usr/lib/lua/luci/controller/noddos.lua
* [40_luci-noddos](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/root/etc/uci-defaults/40_luci-noddos) -> /etc/uci-defaults/40_luci-noddos

The script to install all the bits is:

    PWD=$CWD
    cd /www/cgi-bin
    wget https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/htdocs/cgi-bin/clientdetails
    chmod 755 clientdetails
    mkdir -p /usr/lib/lua/luci/view/noddos
    cd /usr/lib/lua/luci/view/noddos
    wget https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/view/noddos/clients.htm
    cd /usr/lib/lua/luci/model/cbi/
    wget https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/model/cbi/noddos.lua
    cd /usr/lib/lua/luci/controller
    wget https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/controller/noddos.lua
    cd /etc/uci-defaults
    wget https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/root/etc/uci-defaults/40_luci-noddos
    uci set luci.ccache.enable=0
    uci commit luci
    cd $CWD



# Configuring Noddos
Go to the [Luci Noddos configuration page](https://192.168.1.1/cgi-bin/luci/admin/network/noddos) and whitelist the IP- or MAC addresses of the devices that you don't want monitored. Whitelisting them here will also make sure their data does not get uploaded to the Noddos cloud.

Also edit the LanInterfaces list in /etc/noddos/noddos.conf-base. You should put both physical LAN interfaces and bridge interfaces. For example, on a Linksys WRT 1200 AC, the entry would be ['eth0', 'br-lan']. Run 'service noddos restart' after editing this file.
   