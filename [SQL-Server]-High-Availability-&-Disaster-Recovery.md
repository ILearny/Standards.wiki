[HA] High Availability -> minimum downtime
[DR] Disaster Recovery -> Quick time to recover

# SQL Server Transaction Log:
Purpose:
  - Critical to the integrity of DB
  - Critical for the mission of HA/DR
  - Critical for the operation of HA/DR

Transaction: An individual unit of work (ACID - Atomic, Consistent, Isolated, Durable)

# DB Recovery:
 - Recovery is a process by which SQL Server ensures a DB is brought online in a consistent state after:
   - Crash Recovery
   - Restore from Backup

# Recovery Types: [Recovery Model]  parameter in SQL
- Simple Recovery 
   - Log is mainly used for crash recovery
   - Supports Full Backup & Differential Backup
   - Full Backup :: All data pages copied + last transaction log data
   - Differential Backup :: Only Changed data pages are copied (after full data backup)
   - Easy to Manage
   - Loss of all transactions that have occurred after last Full/Diff backup
- Full Recovery
   - Log supports crash recovery and log backups
- Bulk Logged Recovery
