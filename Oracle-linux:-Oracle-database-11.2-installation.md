Quick and dirty guide to install oracle database 11.2 on oracle linux 6. Use it for local installation only

fix for eth0:



1. Disable firewall and Selinux:

* `chkconfig iptables off`
* `chkconfig ip6tables off`
* `service iptables stop`
* `service ip6tables stop`
* `vi /etc/selinux/config`

change SELinux=enforcing to SELinux=disabled

* `reboot`

2. Download database files part 1 and 2 from http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html (Linux x86-64)

3. 