# Non-Standard/Orphan/Non-Jarvis PDB Migrations

**Method:** Non-Standard/Orphan/Non-Jarvis PDB Migration  
**Created By:** Hrushikesh/Anuradha  
**Date:** 12/19/2025  
**Version:** V1  

## Important Notes
1. Check Active Sessions
2. Check Service Status
3. Create Directory
4. Take Export Backup
5. Drop PDB
6. Delete OUD service

## Pre-Migration Activities
1. Create New Empty PDB  
2. Connect to the server

```sql
sqlplus / as sysdba
alter session set container=<PDB_NAME>;
showpdbs
```

3. Stop services associated with the PDB
!srvctl status service -d $DBNAME -s <SERVICE_NAME>
!srvctl config service -d $DBNAME -s <SERVICE_NAME>
!srvctl stop service -d $DBNAME -s <SERVICE_NAME>
4. Perform Pre-checks

## Migration
1. Take export for backup
2. Connect to the server for new PDB
3. Import dump-files to new cluster

## Post-Migration Activities
1. Perform Post-checks
2. Share creds with user to check connectivity
