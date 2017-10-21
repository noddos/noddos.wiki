You can now use opkg and the Luci Software management web page to install the Noddos UI but if you want to run the latest and greatest then download & copy the following files for the LUCI user interface to your router:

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


