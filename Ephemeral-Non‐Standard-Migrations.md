## Non-Standard/Orphan/Non-Jarvis PDB Migration  

**Purpose:** This SOP outlines the standardized steps to migrate a Non-Standard / Non-Jarvis Pluggable Database (PDB) to a target environment while ensuring data integrity and service continuity.  
**Created By:** Hrushikesh Sarode  
**Reviewed By:** Anuradha Bondre  
**Date:** 12/19/2025  
**Version:** V1

---
### Important Notes
1. Migration must be executed during an approved maintenance window with prior stakeholder notification.
2. Ensure no active user or application sessions exist on the source PDB before starting the migration.
3. A full and validated export backup of the source PDB is mandatory before any migration or cleanup activity.
4. All application services, scheduler jobs, and external integrations must be stopped prior to export.
5. Verify sufficient disk space on both source and target systems for dump files, logs, and datafiles.
6. Carefully review Data Pump export and import logs and address any errors or warnings immediately.
7. The source PDB must not be dropped or decommissioned until successful validation and formal sign-off are obtained.
---
### Pre-Migration Activities

**1. Create new empty PDB**  

Provision a new empty PDB in the target cluster with required parameters in Jarvis.

<img width="552" height="310" alt="new pdb profile" src="https://github.com/user-attachments/assets/cf5f9e41-cc31-4cb8-9153-662f50dfb7b8" />  

**2. Connect to the server**

Login to the source database host and verify database and PDB accessibility.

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

Stop all database services linked to the source PDB to avoid data changes during migration.

```sql
SYS:T0002221>!srvctl status service -d $DBNAME -s ETNMS_DEV_01_S1
 
SYS:T0002221>!srvctl config service -d $DBNAME -s ETNMS_DEV_01_S1
 
SYS:T0002221>!srvctl stop service -d $DBNAME -s ETNMS_DEV_01_S1
```

**4. Perform Pre-checks**

Validate active sessions, invalid objects, tablespace usage, and ensure sufficient backup space is available.

```sql
SYS:T0002221>set echo on;
 
SYS:T0002221>spool export_prechecks.log
 
SYS:T0002221>@/var/las-ute-scratch/Jarvis_PDB_Migration_do_not_delete/scripts/precheck.sql
 
SYS:T0002221>spool off;
```
---
### Migration
**1. Take export for backup**

Perform a full logical export of the source PDB using Data Pump to serve as both backup and migration source.

```sql
T0002221> vi expdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par

T0002221> export $ORACLE_PDB_SID=ETNMS_DEV_01_DOTCOM

T0002221> nohup expdp parfile=expdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par &
 
T0002221> tail -20f nohup.out
```

**2. Connect to the server for new PDB**

Login to the target database host and confirm the new PDB is open and ready for import.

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

Import the exported dump files into the target PDB and monitor logs for errors or warnings.

```sql
T1004711> vi impdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par

T1004711> export $ORACLE_PDB_SID=ETNMS_DEV_01

T1004711> nohup impdp parfile=expdp_ETNMS_DEV_01_DOTCOM_16DEC2025.par &
 
T1004711> tail -20f nohup.out
```
---
### Post-Migration Activities
**1. Perform Post-checks**

Validate object status, compile invalid objects, verify data consistency, and confirm PDB open mode.

```sql
SYS:T1004711>@/var/las-ute-scratch/Jarvis_PDB_Migration_do_not_delete/scripts/precheck.sql
 
SYS:T1004711>@$ORACLE_HOME/rdbms/admin/utlrp.sql
 
SYS:T1004711>select owner, object_name, object_type from dba_objects where status='INVALID';
 
SYS:T1004711>!srvctl status service -d $DBNAME -s ETNMS_DEV_01_S1
```

**2. Share creds with user to check connectivity**

Share required database credentials with application/user teams for connectivity and functional validation.

<img width="666" height="372" alt="share creds" src="https://github.com/user-attachments/assets/d469dcc4-66c9-4a1c-a531-43613c0b1984" />

**3. Decommission the old PDB**

After successful validation and sign-off, drop the source PDB.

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

Also, remove services for source PDB manually, if required.
```sql
SYS:T0002221>!srvctl stop service -d $DBNAME -s ETNMS_DEV_01_S1
```
---
### Completion Criteria
The migration is considered successfully completed when:
1. Target PDB is open in READ WRITE mode and accessible.
2. No invalid database objects remain after post-migration checks.
3. Data Pump export and import completed successfully with logs reviewed.
4. Application and user connectivity is verified on the target PDB.
5. Source PDB should be decommissioned only after formal sign-off.