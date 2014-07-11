Task: need to run custom shell script when certain network interface (eth0 for example) is up

1) create script 

* `vi /sbin/ifup-local`

https://github.com/buuren/oracle-linux/blob/master/ifup-local

2) check your ifup-post script:

* `vi /etc/sysconfig/network-scripts/ifup-post*
* At the end of the scripts you can see how notifications is done:

> # Notify programs that have requested notification
> do_netreport

> if [ -x /sbin/ifup-local ]; then
>     /sbin/ifup-local ${DEVICE}
> fi

> exit 0

