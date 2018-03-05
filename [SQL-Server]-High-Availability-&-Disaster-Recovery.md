[HA] High Availability -> minimum downtime
[DR] Disaster Recovery -> Quick time to recover

# SQL Server Transaction Log:
Purpose:
  - Critical to the integrity of DB
  - Critical for the mission of HA/DR
  - Critical for the operation of HA/DR

Transaction: An individual unit of work (ACID - Atomic, Consistent, Isolated, Durable)

# Recovery Types:
- Recovery is a process by which SQL Server ensures a DB is brought online in a consistent state after:
   Crash Recovery
   Restore from Backup
- Simple Recovery 
- Full Recovery
- Bulk Logged Recovery
