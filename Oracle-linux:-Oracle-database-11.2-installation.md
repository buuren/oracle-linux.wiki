Quick and dirty guide to install oracle database 11.2 on oracle linux 6. Use it for local installation only

1. Disable firewall and Selinux:

* `chkconfig iptables off`
* `chkconfig ip6tables off`
* `service iptables stop`
* `service ip6tables stop`
* `vi /etc/selinux/config`

change SELinux=enforcing to SELinux=disabled

* `reboot`

2. Download database files part 1 and 2 from http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html (Linux x86-64). 

3. Fix hostname:

* `vi /etc/hosts`

> 192.28.54.117 oracle6.ucm10g oracle6

4. Fix minimum parameter settings

Quick and dirty guide to install oracle database 11.2 on oracle linux 6. Use it for local installation only

1. Disable firewall and Selinux:

* `chkconfig iptables off`
* `chkconfig ip6tables off`
* `service iptables stop`
* `service ip6tables stop`
* `vi /etc/selinux/config`

change SELinux=enforcing to SELinux=disabled

* `reboot`

2. Download database files part 1 and 2 from http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html (Linux x86-64). 

3. Fix hostname:

* `vi /etc/hosts`

> 192.28.54.117 oracle6.ucm10g oracle6

4. Fix minimum parameter settings

> fs.suid_dumpable = 1

> fs.aio-max-nr = 1048576

> fs.file-max = 6815744

> kernel.shmall = 2097152

> kernel.shmmax = 536870912

> kernel.shmmni = 4096

> kernel.sem = 250 32000 100 128

> net.ipv4.ip_local_port_range = 9000 65500

> net.core.rmem_default = 262144

> net.core.rmem_max = 4194304

> net.core.wmem_default = 262144

> net.core.wmem_max = 1048586

Apply changes:

`/sbin/sysctl -p`

5. Change limits for oracle user:

> oracle              soft    nproc   16384

> oracle              hard    nproc   16384

> oracle              soft    nofile  4096

> oracle              hard    nofile  65536

> oracle              soft    stack   10240

6. Create oracle user and groups (to install and run Oracle database as)

`groupadd -g 501 oinstall`

`groupadd -g 502 dba`

`useradd -u 502 -g oinstall -G dba oracle`

`passwd oracle`