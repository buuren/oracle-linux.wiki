as root:

Download zerofree: http://intgat.tigress.co.uk/rmy/uml/index.html

Install deps: yum install e2fsprogs-dev*

* Extract: tar -zxvf
* cd into directory
* Compile: gcc -lext2fs -o zerofree zerofree.c
* run in single user mode: init 1
* view your partition table: df -kh / fdisk -l
* mount as read only the partitions you want to reduce size: mount -o remount,ro /dev/sdb1
* delete empty blocks: zerofree -v /deb/sdb1
* halt system
* Now VBOX can shrink disk: VBoxManage modifyhd my-large-file.vdi –compact

If you need to shrink root volume:

* boot in rescue mode
* mount as read only
* same as before