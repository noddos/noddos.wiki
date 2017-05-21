# Introduction
People will have understandable concerns about their privacy when collecting traffic statistics and device info from their network and uploading that to a cloud system. I'll address these concerns by:
* Explaining why the data is collected.
* Show how you can configure the client to only upload the data you allow it to upload or configure the client to not upload any data at all.
* Describe what tracking data is added by the cloud system.
* Provide some samples of data that gets uploaded.

# Why upload
The goal of Noddos is to prevent IOT devices in your home from sending rogue traffic flows to the Internet. Think DDOS attacks by botnets or smart TVs sending video recordings of your family life to some government agency. To do that, at a high level we need to know what the regular traffic flows of a device are and then either alert on or block irregular traffic flows. The Noddos client needs to understand what the regular traffic flows are of an IOT device. To do that:
* It needs to first identify the device, for example it needs to know the manufacturer and the model. We need to develop a device database of the huge and ever increasing amount of devices that exist and for each device we need to specify how we can identify that device. That's why the Noddos client uploads device attributes of each device it can't identify. We investigate these attributes and create a device profile for the database so that in the future, the Noddos client can identify the device.
* Once we are able to identify a device, finding out the regular traffic flows for a device is doable but is not sufficient: A firmware upgrade or configuration change by the device vendor may change these traffic flows. So the regular traffic flows will change over time. Looking at the traffic flows of an individual device doesn't allow you to see whether a traffic flow is a regular flow or whether the flow is initiated by hacked firmware on the device. However, if we look at the traffic flows of a large population of that device, we have a much better chance of identifying whether the flow should be considered as regular or coming from hacked device. Suppose we have reporting for 1000 Enphase devices that they communicate with ping.enphase.com and firmware.enphase.com. The first use case is that an increasing number of Enphase devices communicate with firmwarev2.enphase.com. That would likely be a regular flow caused by a firmware upgrade. A second case would be where an increasing but still small amount of devices communicate with 208.45.112.13. That might show that those devices are part of a botnet. A third use case would show an increasing amount of Enphase devices communicating with api.somecompany.com. If we would manually look up the domain ownership of enphase.com and somecompany.com we might discover they are owned by the same company so that this new flow should likely be permitted. To be able to manage such use cases and likely going forward many other use cases, we need ongoing reporting of communication flows per device model.
# Configuring what (if any) data gets uploaded
The Noddos several mechanisms both in the client to specify what data gets uploaded or disable the upload of data completely:
* In the client you can whitelist IPv4, IPv6 and MAC addresses and no data for matching devices will be collected and stored by the Noddos client.
* The client will not upload any traffic for devices that are matched to a device profile with the `UploadStats' key set to False. For example, the device profile for Windows PCs specifies that no data for matching devices will be uploaded.
* You can disable the data upload completely by configuring "TrafficReportInterval": 0 in the Noddos client configuration file.

# Additional data tracked by the cloud
The cloud should not store any information that identifies the user that uploaded the data or network or devices on it for which the data is uploaded, unless the user specifies otherwise. However, the API in the cloud needs to implement some measures to prevent it gets DDOS'd itself or bogus data gets uploaded.

The Noddos client identifies itself to the cloud with a self-signed certificate. The API stores the number of certificates reported by a source IP address and limits the number of certificates that can be used per day by that source IP address. The API then limits the number devices and traffic reports per device type that can be uploaded per certificate over a 7 day period. 

The data stores for device- and traffic-stats do not store the source IP address from which the API was called or the certificate that was used to identify the Noddos client to the API. So all that can be retrieved from the additional backend data is for what source IP addresses called what APIs in the last 24 hours for what device types. If the client doesn't change its certificate then that mapping from source IP address to the device types it reported for will be available for 7 days. 

The data stores for device- and traffic-stats do store timestamps but as the timestamps are inserted just before the data is persisted and there is an asynchronous message bus between the API and the workers that insert the timestamp and store the data, the timestamps would not be tracking back to source IP addresses of clients once there is a sufficient large client base.

In the future, we plan to implement web-pages where user can see the history of his reports. Obviously, that would require tracking data back to users so when we implement that functionality, the user would have to opt-in to enable it.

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
        "DhcpVendor": "",
        "Hostname": "",
        "MacOid": "1c:1b:0d",
        "SsdpFriendlyName": "",
        "SsdpLocation": "",
        "SsdpManufacturer": "",
        "SsdpManufacturerUrl": "",
        "SsdpModelName": "",
        "SsdpModelUrl": "",
        "SsdpSerialNumber": "",
        "SsdpServer": "",
        "SsdpUserAgent": "Google Chrome/58.0.3029.96 Linux"
