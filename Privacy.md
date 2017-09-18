# Introduction
People will have understandable concerns about their privacy when collecting traffic statistics and device info from their network and uploading that to a cloud system. The Noddos client and cloud API have a number of features to address these concerns. To give a full overview, we'll:
* Explain why the data is collected.
* Show how you can configure the client to not upload any data at all or only upload the data you allow it to upload .
* Describe what tracking data is added by the cloud system.
* Provide some samples of data that gets uploaded.

# Why upload?
The goal of Noddos is to prevent IOT devices in your home from sending rogue traffic flows to the Internet. Think DDOS attacks by botnets or smart TVs sending video recordings of your family life to some government agency. To do that, at a high level we need to know what the regular traffic flows of a device are and then either alert on or block irregular traffic flows. The Noddos client needs to understand what the regular traffic flows are of an IOT device. To do that:
* It needs to first identify the device, for example it needs to know the manufacturer and the model. We need to develop a device database of the huge and ever increasing amount of devices that exist and for each device we need to specify how we can identify that device. That's why the Noddos client uploads device attributes of each device it can't identify. We investigate these attributes and create a device profile for the database so that in the future, the Noddos client can identify the device.
* Once we are able to identify a device, finding out the regular traffic flows for a device is doable but is not sufficient: A firmware upgrade or configuration change by the device vendor may change these traffic flows. So the regular traffic flows will change over time. Looking at the traffic flows of an individual device doesn't allow you to see whether a traffic flow is a regular flow or whether the flow is initiated by hacked firmware on the device. However, if we look at the traffic flows of a large population of that device, we have a much better chance of identifying whether the flow should be considered as regular or coming from hacked device. Suppose we have reporting for 1000 Enphase devices that they communicate with ping.enphase.com and firmware.enphase.com. The first use case is that an increasing number of Enphase devices communicate with firmwarev2.enphase.com. That would likely be a regular flow caused by a firmware upgrade. A second use case could be where an increasing but still small amount of devices communicate with 208.45.112.13. That might show that those devices are part of a botnet. A third use case would show an increasing amount of Enphase devices communicating with api.somecompany.com. When we would manually look up the domain ownership of enphase.com and somecompany.com we might discover they are owned by the same company so that this new flow should likely be permitted. To be able to manage such use cases and likely going forward many other use cases, we need ongoing reporting of communication flows per device model from a large number of devices.

# Configuring what (if any) data gets uploaded
The Noddos client has several configuration options to specify for which devices data gets uploaded to the cloud API or to disable the upload of data completely:
* In the client you can whitelist IPv4, IPv6 and MAC addresses and no data for matching devices will be collected, stored or uploaded by the Noddos client.
* The client will not upload any traffic for devices that are matched to a device profile with the `UploadStats' key set to False. For example, the device profile for Windows PCs specifies that no data for matching devices will be uploaded.
* You can disable the data upload completely by configuring "TrafficReportInterval": 0 in the Noddos client configuration file.

# Additional data tracked by the cloud
The cloud should not store any information that identifies the user that uploaded the data or that identifies the network or the devices for which data is uploaded, unless the user specifies otherwise. However, the API in the cloud needs to implement some measures to prevent it gets DDOS'd itself or from bogus data getting uploaded. To do this, some metadata about who calls the APIs for what device profiles must be stored in the cloud.

To preserve the privacy of users, the metadata of the uploads is stored separately from the payload. The metadata is stored in a non-persistent data store and expires after 7 days. So any information about who uploaded data for what device profiles is erased after 7 days. The payload of the uploads is stored in persistent data stores but does not include information on who uploaded the data.

The only information that could allow discovering who uploaded what payload data would be the timestamps that are in both data stores. If there is a small population of clients then matching the timestamps could allow the data in both data stores to be correlated. We mitigate that problem by storing the metadata and the payload in different data stores that are implemented in different security zones. You would have to have access to both to be able to attempt to correlate the two. Additionally, the payload is stored after going through an async message bus, providing some variation between the timestamps of the payload and the metadata, with the latter not going through the async message bus. Going forward, we want to make the timestamps in the persistent data stores less granular so that it is not possible to correlate them.

In the future, we plan to implement web-pages where user can see the history of his or her reports. Obviously, that would require tracking data back to users so when we implement that functionality, the user will have to opt-in to enable it.

# Examples of client data uploaded:
The noddos client in debug mode saves a copy of the uploaded data in /tmp. Here are examples of uploaded data:

v1-uploadstats.json:

        "DeviceProfileUuid": "6e617357-5a44-4f5a-8675-5ecba34055be",
        "TrafficStats": [
            "ping.enphase.com",
            "firmware.enphase.com",
            "255.255.255.255",
            "192.154.108.74",
            "198.61.130.44",
            "132.163.4.102"
        ]

v1-uploaddevices.json:

        "DhcpHostname": "",
        "DhcpVendor": "udhcp-5.0.1",
        "Hostname": "",
        "MacOid": "1c:1b:0d",
        "SsdpFriendlyName": "",
        "SsdpLocation": "http://<IP-address-removed>/info.html",
        "SsdpManufacturer": "SomeCompany",
        "SsdpManufacturerUrl": "",
        "SsdpModelName": "Smartwatch200",
        "SsdpModelUrl": "",
        "SsdpSerialNumber": "",
        "SsdpServer": "",
        "SsdpUserAgent": "Google Chrome/58.0.3029.96 Linux",
        "MdnsOs": "Windows 10",
        "MdnsHw": "SomeCompany SomeModel",
        "MdnsUrl": "http://<IP-address-removed>/web/BONJOUR",
        "MdnsManufacturer": "SomeCompany",
        "MdnsModelName": "SomeModel"
