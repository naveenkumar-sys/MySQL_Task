
# MySQL Task 8

This repository contains SQL queries and exercise outputs for "MySQL Task 8".

**Project purpose:** demonstrate SQL queries, record expected outputs, and provide a minimal workflow for running and verifying the exercises.

**Repository contents**
- `Querys.txt` — SQL queries for the task (primary exercises to run).
- `Task.txt` — Task description and requirements.
- `WorkOut/CMD_WorkOUT.txt` — Example command-line output or results for verification.

**Prerequisites**
- MySQL server (or compatible client) installed and running.
- A database with the tables referenced in the queries (see `Task.txt` for schema/requirements).

**How to run the queries**
1. Open your MySQL client (CLI or GUI) and connect to the target database.
2. Review `Task.txt` for the required schema; create the schema/tables if needed.
3. Run the SQL statements from `Querys.txt` in order. Example (CLI):

```powershell
mysql -u <user> -p <database_name> < Querys.txt
```

Or paste and run individual statements in a GUI client.

**Verifying results**
- Compare produced outputs with `WorkOut/CMD_WorkOUT.txt` to confirm expected results.

**Notes & tips**
- Make backups before running destructive statements.
- If queries reference sample data, ensure sample data is loaded first.

**Contact / Author**
If you'd like changes or a more detailed README (schema, sample data, step-by-step screenshots), tell me what to add.
