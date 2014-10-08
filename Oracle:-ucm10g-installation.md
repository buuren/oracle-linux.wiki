OS name: Oracle Linux Server release 6.5
OS version: Linux oracle6.ucm10g 2.6.39-400.17.1.el6uek.x86_64 #1 SMP Fri Feb 22 18:16:18 PST 2013 x86_64 x86_64 x86_64 GNU/Linux

This guide assumes you already have Oracle Database 11.2 installed

# Preparations


### Create system database user for UCM service:

* `sqlplus sys/oracle as sysdba`
* `create user WCM identified by WCM;`
* `alter profile default limit password_life_time unlimited;`
* `alter user WCM identified by WCM;`

### Download all packages