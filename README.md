# Database recovery guide

**English** · [简体中文](README.zh-CN.md) · [Recovery cases](https://github.com/fixdatabase/database-recovery-cases)

When a database stops working, what can the surviving files tell you? These guides from FixDatabase explain how to choose a recovery source and check what you get back.

## SQL Server

### [When an MDF won't attach or a BAK won't restore](sql-server-recovery.md)

Compare data files, transaction logs, backups and disk images. Follow a SQL Server 2008 R2 restore that stopped at 80%, then use an order reconciliation example to plan verification.

[Read in English](sql-server-recovery.md) · [中文版](sql-server-recovery.zh-CN.md)

## Before you start

Keep the original files unchanged and work on copies. Record the engine version, the exact error and the time of the last known good backup. Keep customer files and credentials out of public issues.

[FixDatabase](https://www.fixdatabase.com/) · [Technical support](mailto:fixdatabase@163.com)
