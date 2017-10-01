Noddos persists data in the DeviceMatches.json and DeviceDump.json files. Reading these is not a great user experience so for  Project LEDE routers, you can use the Luci interface to browse the data in these files with a UI. For Linux DIY routers and firewalls,  I've done a basic port the of the Luci web pages for Noddos to an OpenResty application server that you can install on your Linux server. A very web-0.1 (but usable) pair of web pages are available as LUA templates that run on the nginx-based OpenResty application server. 

* To install these web pages, you need to install the OpenResty server on your linux distribution with [these installation instructions](https://openresty.org/en/linux-packages.html). E.g. for Ubuntu:

        wget -qO - https://openresty.org/package/pubkey.gpg | sudo apt-key add -
        sudo apt-get -y install software-properties-common
        sudo add-apt-repository -y "deb http://openresty.org/package/ubuntu $(lsb_release -sc) main"
        sudo apt-get update

* Install the [Bungle LUA Resty templates](https://github.com/bungle/lua-resty-template) tooling

        sudo opm get bungle/lua-resty-template

* sudo vi /usr/local/openresty/nginx/conf/nginx.conf to add the following just before the 'location / {' line:

        location /noddos/clientdetails.html {
            content_by_lua '
                local template = require "resty.template"
                template.caching(false)
                template.render("clientdetails.html")
            ';
        }
        location /noddos/clients.html {
            content_by_lua '
                local template = require "resty.template"
                template.caching(false)
                template.render("clients.html")
            ';
        }

* Execute the following shell commands:

       sudo mkdir /var/lib/noddos/www; 
       sudo cp noddos/files/openresty/{clients,clientdetails}.html /var/lib/noddos/www
       sudo service restart openresty

* Point your browser to http://(ip-of-your-server)/noddos/clients.html
