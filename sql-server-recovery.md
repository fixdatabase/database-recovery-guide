# SQL Server recovery when an MDF won't attach or a BAK won't restore

[Guide index](README.md) · [简体中文](sql-server-recovery.zh-CN.md)

A disk failure wiped out the MDF and LDF of a SQL Server 2008 R2 database. The only backup was damaged too. After engineers repaired the backup and retried the restore, SQL Server reported page error 3183 at 80% and stopped.

**The progress indicator measured the restore operation. It could not tell the team how many business records were recoverable.** Start by listing what survived and identifying the tables and time range that matter most.

## 1. Choose a source to examine

| Incident | Examine first | Question to answer |
| --- | --- | --- |
| Attach fails and the LDF is missing or damaged | A copy of the MDF | Can you identify the target table and extract records from readable pages? |
| Accidental deletion or update | Backups, data files and retained LDF records | Do they cover the period around the change? |
| A normal restore fails | A copy of the BAK | Can you read the backup set, file list and relevant data pages? |
| Files were deleted or a volume was formatted | An image of the original disk | Can you identify pages and fragments belonging to the database? |

Suppose someone deleted orders on Monday afternoon. Check when the last usable backup finished and whether the log covers the deletion. A Sunday backup alone cannot tell you which orders arrived on Monday.

## 2. Determine how much of the backup is readable

![SQLRescue showing backup metadata, timestamps and database files](sql-server-backup.png)

The top pane lists input and output files. The middle pane shows the backup set, and the bottom pane lists database files. Check the database name, version, backup interval and file list before inspecting the pages for each target table. Readable metadata alone cannot establish row completeness.

In the incident above, the team used FixDatabase tools to convert readable backup content into database files. They extracted user tables, views, triggers, stored procedures and foreign keys into a new database. The customer verified the result. The case record gives no per-table recovery percentage.

## 3. Verify business results

For an order system, a practical acceptance check might look like this.

1. Match order headers to lines by order ID on both sides of the incident. Flag orphaned lines and missing details.
2. Compare totals against an existing statement for the same date range and order status. Keep a list of differences.
3. Run the relevant views and reports in an isolated validation database. If individual orders match but a report differs, inspect the views, stored procedures and their dependencies.

List the tables verified, gaps in time coverage and functions still awaiting tests. Business users can then decide which records to put back into use.

---

Adapted from FixDatabase’s WeChat introduction to SQLRescue. The order workflow is an illustrative acceptance test.

[SQLRescue product details](https://www.fixdatabase.com/product/10) · [Technical support](mailto:fixdatabase@163.com)
