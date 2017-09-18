Clone the [Noddos repository from Github](https://github.com/noddos/noddos) and copy the following files for the LUCI user interface:

* files/clientdetails -> /www/cgi-bin
* files/clients.htm -> /usr/lib/lua/luci/view/admin_status
* files/dkjson.lua -> /usr/lib/lua
* files/noddos.lua -> /usr/lib/lua/luci/model/cbi/admin_network

We need to modify the menu structure of the Luci web interface to point to the Noddos Client and Configuration pages. First edit the file /usr/lib/lua/luci/controller/admin/status.lua. Insert on line 15:

    if nixio.fs.access("/usr/lib/lua/luci/view/admin_status/clients.htm") then
        entry({"admin", "status", "clients"}, template("admin_status/clients"), _("Clients"), 3)
    end

Then edit /usr/lib/lua/luci/controller/admin/network.lua, insert on line 116:

    if nixio.fs.access("/usr/lib/lua/luci/model/cbi/admin_network/noddos.lua") then
        page = entry({"admin", "network", "noddos"}, cbi("admin_network/noddos"), nil)
        page.target = cbi("admin_network/noddos")
        page.title = _("Client Tracking")
        page.order = 55
        page.leaf = true
    end

To make sure Luci picks up the menu and module changes, execute:

    rm /tmp/luci-modulecache
    rm /tmp/luci-indexcache
