### Compilation for a Home Gateway running firmware of the [Lede project](https://lede-project.org/) for Noddos
Noddos can be compiled and installed on most if not all of the platforms supported by Lede 17.01.x releases. Use these instructions to generate your own package. These instructions are based on the Lede 17.01.2 release.

    mkdir -p noddosbuild/package/{noddos,libtins}
    cd noddosbuild
    wget https://raw.githubusercontent.com/noddos/noddos/master/lede/packages/noddos/Makefile -O package/noddos/Makefile
    ROOTDIR=$PWD

Download the Lede project SDK v17.01.2 for your platform from [Lede Table of Hardware](https://lede-project.org/toh/start)

    tar xf <SDK-for-your-platform-tarbar>
    cd <SDK-directory-for-your-platform>
    echo "src-link custom $ROOTDIR/package" >>feeds.conf.default

    make menuconfig

In the firmware build menu:
- Select "Global Build Settings" and press enter, in the submenu deselect/exclude the following options:
- "Select all target specific packages by default"
- "Select all kernel module packages by default"
- "Select all userspace packages by default"
- "Cryptographically sign package lists"
- Select the Save menu option, save to '.config' and then select 'Exit' and again 'Exit'

Then execute the following commands:

    ./scripts/feeds update -a
    ./scripts/feeds install noddos
    make menuconfig

In the firmware build menu:
- Enable building of the Noddos package, go to "Network" menu, have Noddos build as module ('M')
- Select the Save menu option, save to '.config' and then select 'Exit' and again 'Exit'

Now we just have to build the packages:

    make -j4

Change the architecture directory and architecture ipkg to match your HGW platform

    scp bin/packages/arm_cortex-a9_vfpv3/custom/libtins-v3.5-1_arm_cortex-a9_vfpv3.ipk root@<HGW-IP>:
    scp bin/packages/arm_cortex-a9_vfpv3/custom/noddos-v0.5.0-1_arm_cortex-a9_vfpv3.ipk root@<HGW-IP>:

On your router, execute:

    opkg install libtins-v3.5-1_arm_cortex-a9_vfpv3.ipk
    opkg install noddos-v0.5.0-1_arm_cortex-a9_vfpv3.ipk

You'll want to enable periodic downloads of Device Profiles so that your Noddos stays up to date with the latest updates of how to identify devices and what traffic restrictions should be applied. Simply add a crontab entry using your ssh client:

    crontab -e
        23 */3 * * * /usr/bin/getnoddosdeviceprofiles; if [ $? -gt 0 ]; then service noddos reload; fi

To help build a big device profile database, enable the anonymous upload of device data using your ssh client:

    uci set noddos.@noddos[0].upload='1'
    uci commit
    service noddos restart

 
