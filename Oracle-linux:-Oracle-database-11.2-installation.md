Quick and dirty guide to install oracle database 11.2 on oracle linux 6. Use it for local installation only

### Requirements:

1.Disable firewall and Selinux:

* `chkconfig iptables off`
* `chkconfig ip6tables off`
* `service iptables stop`
* `service ip6tables stop`
* `vi /etc/selinux/config`

change SELinux=enforcing to SELinux=disabled

* `reboot`

2.Download database files part 1 and 2 from http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html (Linux x86-64). 

3.Fix hostname:

* `vi /etc/hosts`

> 192.28.54.117 oracle6.ucm10g oracle6

4.Fix minimum parameter settings

`vi /etc/sysctl.conf`

> fs.suid_dumpable = 1

> fs.aio-max-nr = 1048576

> fs.file-max = 6815744

> kernel.shmall = 2097152

> kernel.shmmax = 2073047040

> kernel.shmmni = 4096

> kernel.sem = 250 32000 100 128

> net.ipv4.ip_local_port_range = 9000 65500

> net.core.rmem_default = 262144

> net.core.rmem_max = 4194304

> net.core.wmem_default = 262144

> net.core.wmem_max = 1048586

Apply changes:

`/sbin/sysctl -p`

5.Change limits for oracle user:

`vi /etc/security/limits.conf`

> oracle              soft    nproc   16384

> oracle              hard    nproc   16384

> oracle              soft    nofile  4096

> oracle              hard    nofile  65536

> oracle              soft    stack   10240

6.Create oracle user and groups (to install and run Oracle database as)

* Group to manage oracle software config files `groupadd -g 501 oinstall` 
* Group which will have access to manage software itself `groupadd -g 502 dba`
* `useradd -u 502 -g oinstall -G dba oracle`
* `passwd oracle`

7.Some hack...

`vi /etc/security/limits.d/90-nproc.conf`

> * - nproc 16384

> root       soft    nproc     unlimited

8.Create install dir

`mkdir -p /u01/app/oracle/product/11.2.0/db_1`

`chown -R oracle:oinstall /u01`

`chmod -R 775 /u01`

9. Fix environment variables for oracle user ($HOME/.bash_profile)

> # Oracle Settings

> TMP=/tmp; export TMP

> TMPDIR=$TMP; export TMPDIR

> ORACLE_HOSTNAME=ol6-112.localdomain; export ORACLE_HOSTNAME

> ORACLE_UNQNAME=DB11G; export ORACLE_UNQNAME

> ORACLE_BASE=/u01/app/oracle; export ORACLE_BASE

> ORACLE_HOME=$ORACLE_BASE/product/11.2.0/db_1; export ORACLE_HOME

> ORACLE_SID=DB11G; export ORACLE_SID

> PATH=/usr/sbin:$PATH; export PATH

> PATH=$ORACLE_HOME/bin:$PATH; export PATH

> LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib; export LD_LIBRARY_PATH

> CLASSPATH=$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib; export CLASSPATH

> DISPLAY=YOUR.IP.GOES.HERE:0.0; export DISPLAY

10. Some more packages

`yum install compat-libcap1 compat-libstdc++-33 libstdc++-devel gcc gcc-c++ ksh libaio-devel`

### Installation

1.Install xpdyinfo

`yum -y install xorg-x11-utils`

2.Unziz both installation files into same folder

`pwd`

> /home/oracle/

`ls`

> p13390677_112040_Linux-x86-64_1of7.zip  p13390677_112040_Linux-x86-64_2of7.zip

`unzip p13390677_112040_Linux-x86-64_1of7.zip`

`unzip p13390677_112040_Linux-x86-64_2of7.zip`

`./database/runInstaller`

3.Installation

* no email
* no updates
* Create and configure database
* Desktop class
* change global name to what you have defined in Set password
* Group name: oinstall

After install run those 2 scripts. Done

Move to: https://github.com/buuren/oracle-linux/wiki/Oracle:-ucm10g-installation
