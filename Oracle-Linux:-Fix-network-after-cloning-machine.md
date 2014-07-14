1. Problem: after cloning an Oracle Linux virtual machine (in virtualbox), eth0 network interface does not get IP address from DHCP.

2. Reason: After cloning the machine, new MAC address is not updated in Oracle Linux network interface 

3. Solution:

3.1. `rm /etc/udev/rules.d/70-persistent-net.rules`

3.2. edit file **/etc/sysconfig/networking/devices/ifcfg-eth0**

3.3. Remove UUID

3.3. Find property: **HWADDR**

3.4. Either remove it or replace with current MAC address (Open VirtualBox interface -> Right click on your machine -> Settings -> Network -> Adapter 1: Advanced -> MAC Address)

3.5. Reboot machine

3.6. Verify network settings with 

`ifconfig -a`

If there is still no IP:

vi /etc/udev/rules.d/70-persistent-net.rules

comment eth0 config rule and replace eth1 rule with "eth0" interface. Reboot

## [Back home](https://github.com/buuren/oracle-linux/wiki)