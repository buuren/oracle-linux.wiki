Task: need to run custom shell script when certain network interface (eth0 for example) is up

1) create script 

* `vi /sbin/ifup-local`
* `chmod u+x /sbin/ifup-local`

https://github.com/buuren/oracle-linux/blob/master/ifup-local

2) check your ifup-post script:

* `vi /etc/sysconfig/network-scripts/ifup-post*`
* At the end of the scripts you can see how notifications is done:

> if [ -x /sbin/ifup-local ]; then
>
>  /sbin/ifup-local ${DEVICE}
>
> fi

3) By default the script /sbin/ifup-local does not exist, so it needs to be created manually 