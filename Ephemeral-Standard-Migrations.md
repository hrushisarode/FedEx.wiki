## Standard/Jarvis PDB Migration

**Purpose:** This SOP defines the standard procedure for migrating a **Jarvis-managed PDB** using Gold Copy, ensuring consistency, recoverability, and compliance with Jarvis standards.  
**Created By:** Hrushikesh Sarode  
**Reviewed By:** Anuradha Bondre  
**Date:** 12/19/2025  
**Version:** V1

---
### Important Notes
1. Migration must be executed during an approved maintenance window.
2. Ensure no active user or application sessions exist on the source PDB.
3. All Jarvis-managed services must be stopped before migration.
4. A validated export backup must be available before taking the Gold Copy.
5. Gold Copy creation must complete successfully before decommissioning the old PDB.
6. Carefully review Jarvis and Data Pump logs for errors or warnings.
7. Release the target PDB to users only when post-migration validation is completed.
---
### Pre-Migration Activities

**1. Create new empty PDB profile**

Prepare the required new empty PDB profile in Jarvis for the target environment.

<img width="662" height="371" alt="new pdb profile" src="https://github.com/user-attachments/assets/93854020-360b-4086-a9f1-63c2488d5732" />

**2. Connect to the server**

Verify access to the source database and confirm PDB status.

```sql
T0002221> sqlplus / as sysdba
 
SQL*Plus: Release 19.0.0.0.0 - Production on Wed Dec 17 07:38:32 2025
Version 19.28.0.0.0
 
Copyright (c) 1982, 2025, Oracle.  All rights reserved.
 
 
Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.28.0.0.0
 
SYS:T0002221>alter session set container=CSABG_SB_01_DOTCOM;
 
Session altered.
 
SYS:T0002221>show pdbs
 
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
        61 CSABG_SB_01_DOTCOM             READ WRITE NO
```

**3. Stop services associated with the PDB**

Stop all the database services linked to the source PDB.

```sql
SYS:T0002221>!srvctl status service -d $DBNAME -s CSABG_SB_01_DOTCOM_S1
 
SYS:T0002221>!srvctl config service -d $DBNAME -s CSABG_SB_01_DOTCOM_S1
 
SYS:T0002221>!srvctl stop service -d $DBNAME -s CSABG_SB_01_DOTCOM_S1
```

**4. Perform Pre-checks**

Validate active sessions, object status, tablespace usage, and backup readiness.

```sql
SYS:T0002221>set echo on;
 
SYS:T0002221>spool export_prechecks.log
 
SYS:T0002221>@/var/las-ute-scratch/Jarvis_PDB_Migration_do_not_delete/scripts/precheck.sql
 
SYS:T0002221>spool off;
```
---
### Migration
**1. Take export for backup**

Perform a full logical export of the source PDB as a safety backup.

```sql
T0002221> vi expdp_CSABG_SB_01_DOTCOM_17DEC2025.par

T0002221> export $ORACLE_PDB_SID=CSABG_SB_01_DOTCOM

T0002221> nohup expdp parfile=expdp_CSABG_SB_01_DOTCOM_17DEC2025.par &

T0002221> tail -20f nohup.out
```

**2. Take the Gold Copy in Jarvis**

Create a Gold Copy of the source PDB using Jarvis as the authoritative migration source.

<img width="661" height="369" alt="take gold copy" src="https://github.com/user-attachments/assets/80fa2d2e-06c6-43c3-aff1-be9796c4302e" />

**3. Decommission the old PDB from Jarvis**

Remove the source PDB from Jarvis after successful Gold Copy creation.

<img width="661" height="371" alt="delete pdb" src="https://github.com/user-attachments/assets/38a65762-cb76-481e-8365-7f08a1063803" />

**4. Create new PDB with Gold Copy on Jarvis**

Provision the new PDB in Jarvis using the previously created Gold Copy.

<img width="660" height="371" alt="create new pdb with GC" src="https://github.com/user-attachments/assets/7d38a005-aad0-44d4-9bc6-1b1fcba80ff5" />

---
### Post-Migration Activities
**1. Connect to the server for new PDB**

Verify access to the newly created PDB and confirm open mode.

```sql
T1004711> sqlplus / as sysdba
 
SQL*Plus: Release 19.0.0.0.0 - Production on Wed Dec 17 08:34:24 2025
Version 19.28.0.0.0
 
Copyright (c) 1982, 2025, Oracle.  All rights reserved.
 
 
Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.28.0.0.0
 
SYS:T1004711>alter session set container=CSABG_SB_01_DOTCOM;
 
Session altered.
 
SYS:T1004711>show pdbs
 
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
        26 CSABG_SB_01_DOTCOM             READ WRITE NO
```

**2. Perform Post-checks**

Validate object status, compile invalid objects, and ensure data consistency.

```sql
SYS:T1004711>@/var/las-ute-scratch/Jarvis_PDB_Migration_do_not_delete/scripts/precheck.sql
 
SYS:T1004711>@$ORACLE_HOME/rdbms/admin/utlrp.sql
 
SYS:T1004711>select owner, object_name, object_type from dba_objects where status='INVALID';
 
SYS:T1004711>!srvctl status service -d $DBNAME -s CSABG_SB_01_DOTCOM_S1
```

**3. Share creds with user to check connectivity**

Provide required credentials to application users for connectivity and functional validation.

<img width="661" height="370" alt="share creds jarvis" src="https://github.com/user-attachments/assets/a2386f8e-668c-452e-b662-a78699e55af5" />

---
### Completion Criteria
The migration is considered successfully completed when:
1. New Jarvis PDB is created and accessible.
2. No invalid objects remain after post-migration checks.
3. Gold Copy–based migration completed without errors.
4. Application and user connectivity validated successfully.