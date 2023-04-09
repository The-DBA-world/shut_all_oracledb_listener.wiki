## Interactive Shell script to SHUTDOWN All Running Databases & Listeners on the SERVER


````sql
[oracle@localhost ~]$ sh shut_all_oracledb_listener.sh

====================================================================
This script SHUTDOWN All Running Databases & Listeners on the SERVER...
====================================================================

Are You SURE to Shutdown All Running Databases and Listeners? [Y|N] [N]
============================================================
y

Shutting Down All Listeners & Databases After [10 seconds] ...
You can TERMINATE this Procedure by pressing [Ctrl+c]

.
..
...

Shutting Down ALL Databases and Listeners ...

FYI: No Listeners Are Running on This Server.
Shutting Down All Running Instances:
Shutting Down Instance ORCL21C ...
If Hanging Check The Alertlog:
tail -50f /u01/app/oracle/homes/OraDB21Home1/rdbms/log/alert_ORCL21C.log


System altered.


System altered.


System altered.

Database closed.
Database dismounted.
ORACLE instance shut down.
Instance ORCL21C Shut Down Successfully
>> >> >>
Shutting Down Instance TEST ...
If Hanging Check The Alertlog:
tail -50f /u01/app/oracle/homes/OraDB21Home1/rdbms/log/alert_TEST.log

alter system checkpoint
*
ERROR at line 1:
ORA-01109: database not open


alter system checkpoint
*
ERROR at line 1:
ORA-01109: database not open


alter system checkpoint
*
ERROR at line 1:
ORA-01109: database not open


ORA-01507: database not mounted


ORACLE instance shut down.
Instance TEST Shut Down Successfully
>> >> >>
````