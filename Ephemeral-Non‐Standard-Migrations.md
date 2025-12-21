**Method:** Non-Standard/Orphan/Non-Jarvis PDB Migration  
**Created By:** Hrushikesh Sarode  
**Reviewed By:** Anuradha Bondre  
**Date:** 12/19/2025  
**Version:** V1

---
### Important Notes
1. Check Active Sessions
2. Check Service Status
3. Create Directory
4. Take Export Backup
5. Drop PDB
6. Delete OUD service
---
### Pre-Migration Activities

**1. Create new empty PDB**  

<img width="552" height="310" alt="new pdb profile" src="https://github.com/user-attachments/assets/cf5f9e41-cc31-4cb8-9153-662f50dfb7b8" />  

**2. Connect to the server**

```sql
T0002221> sqlplus / as sysdba
 
SQL*Plus: Release 19.0.0.0.0 - Production on Tue Dec 16 08:45:51 2025
Version 19.28.0.0.0
 
Copyright (c) 1982, 2025, Oracle.  All rights reserved.
 
 
Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.28.0.0.0
 
SYS:T0002221>alter session set container=ETNMS_DEV_01_DOTCOM;
 
Session altered.
 
SYS:T0002221>show pdbs
 
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
        27 ETNMS_DEV_01_DOTCOM            READ WRITE NO
```

**3. Stop services associated with the PDB**

```sql
SYS:T0002221>!srvctl status service -d $DBNAME -s ETNMS_DEV_01_S1
 
SYS:T0002221>!srvctl config service -d $DBNAME -s ETNMS_DEV_01_S1
 
SYS:T0002221>!srvctl stop service -d $DBNAME -s ETNMS_DEV_01_S1
```

**4. Perform Pre-checks**

```sql
SYS:T0002221>set echo on;
 
SYS:T0002221>spool export_prechecks.log
 
SYS:T0002221>@/var/las-ute-scratch/Jarvis_PDB_Migration_do_not_delete/scripts/precheck.sql
 
SYS:T0002221>spool off;
```
---
### Migration
**1. Take export for backup**

```sql
T0002221> vi expdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par

T0002221> export $ORACLE_PDB_SID=ETNMS_DEV_01_DOTCOM

T0002221> nohup expdp parfile=expdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par &
 
T0002221> tail -20f nohup.out
```

**2. Connect to the server for new PDB**

```sql
T1004711> sqlplus / as sysdba
 
SQL*Plus: Release 19.0.0.0.0 - Production on Wed Dec 17 08:34:24 2025
Version 19.28.0.0.0
 
Copyright (c) 1982, 2025, Oracle.  All rights reserved.
 
 
Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.28.0.0.0
 
SYS:T1004711>alter session set container=ETNMS_DEV_01;
 
Session altered.
 
SYS:T1004711>show pdbs
 
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
        21 ETNMS_DEV_01                   READ WRITE NO
```

**3. Import dump-files to new cluster**

```sql
T1004711> vi impdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par

T1004711> export $ORACLE_PDB_SID=ETNMS_DEV_01

T1004711> nohup impdp parfile=expdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par &
 
T1004711> tail -20f nohup.out
```
---
### Post-Migration Activities
**1. Perform Post-checks**

```sql
SYS:T1004711>@/var/las-ute-scratch/Jarvis_PDB_Migration_do_not_delete/scripts/precheck.sql
 
SYS:T1004711>@$ORACLE_HOME/rdbms/admin/utlrp.sql
 
SYS:T1004711>select owner, object_name, object_type from dba_objects where status='INVALID';
 
SYS:T1004711>!srvctl status service -d $DBNAME -s ETNMS_DEV_01_S1
```

**2. Share creds with user to check connectivity**

<img width="666" height="372" alt="share creds" src="https://github.com/user-attachments/assets/d469dcc4-66c9-4a1c-a531-43613c0b1984" />

**3. Decommission the old PDB**

Connect to the old database cluster for decommissioning
```sql
T0002221> sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Dec 16 08:45:51 2025
Version 19.28.0.0.0
 
Copyright (c) 1982, 2025, Oracle.  All rights reserved.
 
 
Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.28.0.0.0

SYS:T0002221>alter pluggable database ETNMS_DEV_01_DOTCOM close immediate instances=all;

SYS:T0002221>drop pluggable database ETNMS_DEV_01_DOTCOM including datafiles;
```

Also, remove services for old PDB manually, if required.
```sql
SYS:T0002221>!srvctl stop service -d $DBNAME -s ETNMS_DEV_01_S1
```

