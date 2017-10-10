Download & copy the following files for the LUCI user interface to your router:

* [clientdetails](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/htdocs/cgi-bin/clientdetails) -> /www/cgi-bin/clientdetails
* [clients.htm](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/view/noddos/clients.htm) -> /usr/lib/lua/luci/view/noddos/clients.htm
* [noddos.lua](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/model/cbi/noddos.lua) -> /usr/lib/lua/luci/model/cbi/noddos.lua
* [noddos.lua](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/luasrc/controller/noddos.lua) -> /usr/lib/lua/luci/controller/noddos.lua
* [40_luci-noddos](https://raw.githubusercontent.com/noddos/noddos/master/files/luci-app-noddos/root/etc/uci-defaults/40_luci-noddos) -> /etc/uci-defaults/40_luci-noddos

To make sure Luci picks up the menu and module changes, execute:

    uci set luci.ccache.enable=0
    uci commit luci


