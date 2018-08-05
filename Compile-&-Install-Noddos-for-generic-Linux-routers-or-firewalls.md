### Compilation for a Linux DIY router
Your Linux DIY router should be running a Linux kernel 2.6.13 or newer. These instructions assume you have the development tools such as C++, ld, make, cmake installed.

### Compile Noddos yourself
Install development packages for libcurl, libpcap, libopenssl and libnetfilter_conntrack and install cmake

    sudo apt install libssl-dev libnetfilter-conntrack-dev  \
                     libpcap-dev libcurl4-openssl-dev \
                     libtins-dev libipset-dev cmake

Clone, compile and install yaml-cpp

    git clone https://github.com/jbeder/yaml-cpp.git
    mkdir yaml-cpp/build
    cd yaml-cpp/build
    cmake -DBUILD_SHARED_LIBS=OFF ..
    make
    sudo make install

Clone, compile and install libtins-v4.0

    git clone https://github.com/mfontanini/libtins.git
    mkdir libtins/build
    cd libtins/build
    cmake -DLIBTINS_ENABLE_CXX11=1 -DLIBTINS_ENABLE_ACK_TRACKER=0 -DLIBTINS_ENABLE_WPA2=0 -DLIBTINS_ENABLE_DOT11=0  ..
    make
    sudo make install
    sudo ldconfig

Now compile Noddos

    git clone https://github.com/noddos/noddos
    cd noddos/src
    mkdir Release
    cd Release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make
    sudo apt install openssl libcurl3 brotli wget libnetfilter-conntrack3 ca-certificates ipset iptables-persistent
    make test

### Install Noddos
Install needed apps

    sudo adduser --system --home /var/lib/noddos --shell /bin/false \
         --disabled-login --disabled-password \
         --quiet  --group noddos
    sudo mkdir /etc/noddos
    sudo cp noddos.conf-sample /etc/noddos/noddos.conf
    sudo cp files/noddosconfig.pem /etc/noddos

Edit /etc/noddos.conf, to at least set the LanInterfaces and WanInterfaces and to whitelist the IP addresses of the interfaces of your router

    sudo chown -R root:root /etc/noddos

Directory where DeviceProfiles.json will be downloaded to

    sudo mkdir /var/lib/noddos
    sudo chown noddos:noddos /var/lib/noddos

    sudo install -o 0 -g 0 -s src/noddos /usr/sbin
    sudo install -o 0 -g 0 tools/getnoddosdeviceprofiles /usr/bin
    sudo install -o 0 -g 0 tools/makenoddoscert.sh /usr/bin

    sudo -u noddos bash /usr/bin/getnoddosdeviceprofiles

    cd /etc/noddos
    /usr/bin/makenoddoscert.sh
    sudo chgrp noddos /etc/noddos/noddosapiclient.key
    sudo chmod 640 /etc/noddos/noddosapiclient.key

Install firewall rules. This example puts the NODDOS user-defined chain at the start of the FORWARD chain of the ilter table. You may want to put it in a different location and you may want to specify the interfaces for which you want traffic to be processed by the NODDOS chain

    iptables -N NODDOS
    iptables -t filter -I FORWARD -j NODDOS
    ip6tables -N NODDOS
    ip6tables -t filter -I FORWARD -j NODDOS

Install a cronjob for the root user to frequently download the latest profiles (please pick a randon time of day instead of 3:23am), ie:

    23 */3 * * * bash /usr/bin/getnoddosdeviceprofiles; if [ $? -gt 0 ]; then kill -SIGHUP $(cat /var/lib/noddos/noddos.pid); fi

If you want maximum privacy, create a new client cert every 6 hours or so. That does mean that going forward you may not be able to use some newly developed Noddos portal functions. Create a cronjob for root:

    23 */6 * * * cd /etc/noddos; /usr/bin/makenoddoscert.sh

Noddos needs to be run as root as it will need to make Linux firewall changes.

    sudo noddos
