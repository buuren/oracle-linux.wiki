Login as root

Install:

1) yum install samb
Start:

2) service smb start

Create group and add some users to that group:
3) groupadd sambausers

4) useradd samba1 -G sambausers

5) useradd samba2 -G sambausers

Create samba passwords for:
7) smbpasswd -a samba1

8) smbpasswd -a samba2

Create network share and assign permissions:
9) mkdir -p /home/samba/share -m 775
10) chown -R root /home/samba
11) chgrp -R sambauser /home/samba

Add share to samba config:
`[sambashare]
browseable=yes
path = /home/samba/share
force group = +sambausers
valid users = @sambausers
write list = @sambausers
create mask = 0775
force create mode = 775`