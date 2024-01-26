# WiFi
In addition to all the interfaces used to speak to external devices the ESP32 provides BlueTooth and Wifi for communication with other computers. During the workshop we will not use BlueTooth and for this reason you will not find any information on it withing these Wiki pages.
The WiFi interface can be configured to be
* an access point
* a station interface
When being configured as a station interface there is no need for a router. The ESP32 communicates with other computers through a local network. It has a fixed IP address: 192.168.4.1 and it has no access to the Internet.

In case of a station interface, and this is what we will use, the ESP32 connects to a router and will be seen on the network with and IP address attributed be DHCP (**D**ynamic **H**ost **C**onfiguration **P**rotocol). In this case you need to know the SSID (**S**ervice **S**et **ID**entidier) which is the name of your network, and the password of your router. The ESP32 becomes a normal node on your network and it has Internet access.
## the WiFi library
