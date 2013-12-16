Samba installation and configuration for Oracle Linux.

### Installation


Login as root

Install:

`yum install samba`

Start:

`service smb start`

### Configuration

Create group and add some users to that group:

`groupadd sambausers`

`useradd samba1 -G sambausers`

`useradd samba2 -G sambausers`


Create samba passwords for:

`smbpasswd -a samba1`

`smbpasswd -a samba2`

Create network share and assign permissions:

`mkdir -p /home/samba/share -m 775`

`chown -R root /home/samba`

`chgrp -R sambauser /home/samba`

Add share to samba config:

`vi /etc/samba/smb.conf`

> [sambashare]
>
> browseable=yes
>
> path = /home/samba/share
>
> force group = +sambausers
>
> valid users = @sambausers
>
> write list = @sambausers
>
> create mask = 0775
>
> force create mode = 775

Reload config:

`service smb reload`

### Testing samba connections

1) Login to Linux server.

2) Find your ip-address:

`hostname -I`

**Windows**

Press Win+R and type your ip:

`\\192.168.0.1`

4) In the logging box type samba1/your password

**Linux**

Create mount directory:

`mkdir -p $HOME/sambashare`

Mount share:

`mount -t cifs -o rw,username=samba1,password=123 //192.168.0.1/sambashare $HOME/sambashare`



### Troubleshooting