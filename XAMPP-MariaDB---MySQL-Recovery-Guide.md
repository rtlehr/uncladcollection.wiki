This guide is for the local Unclad Collection development environment using XAMPP on Windows.

> **Important:** Before changing anything in `C:\xampp\mysql\data`, make sure MySQL/MariaDB is stopped.  
> Do **not** delete `ibdata1`, `ib_logfile0`, `ib_logfile1`, or your database folders unless you have a verified backup and know exactly why you are doing it.

## 1. First: Start MariaDB Manually and Read the Real Error

Stop MySQL in the XAMPP Control Panel.

Open **PowerShell as Administrator** and run:

```powershell
cd C:\xampp\mysql\bin
.\mysqld.exe --defaults-file="C:\xampp\mysql\bin\my.ini" --console
```

Look at the final lines.

A healthy startup ends with something similar to:

```text
C:\xampp\mysql\bin\mysqld.exe: ready for connections.
Version: '10.4.32-MariaDB'  socket: ''  port: 3306
```

If PowerShell stays occupied after that, MariaDB is running successfully.

Press `Ctrl+C` when you want to stop the manually started server.

# Problem A: Broken Replication / `Master_info` Errors

Typical errors:

```text
Slave I/O: Fatal error: Invalid (empty) username
Failed to create a new master info file
Reading of some Master_info entries failed
Failed to initialize multi master structures
[ERROR] Aborting
```

You may also see strange filenames such as:

```text
master-2026@002d...
master-version@003a...
relay-log-2026@002d...
```

For a normal local XAMPP development database, replication is not needed.

## Fix

Make sure MySQL is stopped.

Create a backup folder:

```powershell
New-Item -ItemType Directory -Force C:\xampp\mysql\replication-backup | Out-Null
```

Move all replication-state files out of the MySQL data directory:

```powershell
Get-ChildItem C:\xampp\mysql\data -Force |
Where-Object {
    $_.Name -like 'master*.info' -or
    $_.Name -like 'relay-log*.info' -or
    $_.Name -like 'mysql-relay-bin*' -or
    $_.Name -eq 'multi-master.info'
} |
Move-Item -Destination C:\xampp\mysql\replication-backup -Force
```

Verify that none remain:

```powershell
Get-ChildItem C:\xampp\mysql\data -Force |
Where-Object {
    $_.Name -like 'master*.info' -or
    $_.Name -like 'relay-log*.info' -or
    $_.Name -like 'mysql-relay-bin*' -or
    $_.Name -eq 'multi-master.info'
}
```

That command should return **nothing**.

Now start MariaDB manually:

```powershell
cd C:\xampp\mysql\bin
.\mysqld.exe --defaults-file="C:\xampp\mysql\bin\my.ini" --console
```

Success looks like:

```text
Reading of all Master_info entries succeeded
C:\xampp\mysql\bin\mysqld.exe: ready for connections.
```

Once confirmed, stop it with `Ctrl+C` and start MySQL normally from the XAMPP Control Panel.

Keep this folder temporarily:

```text
C:\xampp\mysql\replication-backup
```

Do **not** restore those broken replication files.

# Problem B: Aria Recovery Failure

A previous failure looked like:

```text
Cannot find checkpoint record
Aria recovery failed
Please run aria_chk -r on all Aria tables and delete all aria_log.######## files
Plugin 'Aria' registration as a STORAGE ENGINE failed
```

## Fix

Make sure MySQL is completely stopped.

Open PowerShell as Administrator:

```powershell
cd C:\xampp\mysql\bin
```

Run `aria_chk` against the Aria tables under the MySQL system database:

```powershell
.\aria_chk.exe -r C:\xampp\mysql\data\mysql\*.MAI
```

If you have other `.MAI` files elsewhere in `C:\xampp\mysql\data`, repair those as needed as well.

Then move the Aria log files out of the data directory rather than deleting them immediately:

```powershell
New-Item -ItemType Directory -Force C:\xampp\mysql\aria-backup | Out-Null

Get-ChildItem C:\xampp\mysql\data\aria_log* |
Move-Item -Destination C:\xampp\mysql\aria-backup -Force
```

Then test startup manually:

```powershell
.\mysqld.exe --defaults-file="C:\xampp\mysql\bin\my.ini" --console
```

If MariaDB reaches:

```text
ready for connections
```

the repair worked.

Stop it with `Ctrl+C` and start MySQL normally from XAMPP.

# After MariaDB Is Running

Test Laravel from the project directory:

```powershell
cd C:\Development\uncladcollection
php artisan optimize:clear
php artisan migrate
```

For a clean local development rebuild, if you do **not** need to preserve the local database contents:

```powershell
php artisan migrate:fresh --seed
```

> `migrate:fresh --seed` deletes all tables in the selected database. Never run it against staging or production unless you intentionally want to destroy and rebuild that database.

# Quick Diagnosis Checklist

1. Do not reinstall XAMPP immediately.
2. Stop MySQL completely.
3. Run MariaDB manually with `--console`.
4. Read the final error lines.
5. If you see `Master_info`, `Slave I/O`, or `multi master structures` errors, move replication-state files out of `C:\xampp\mysql\data`.
6. If you see `Aria recovery failed`, run `aria_chk -r` on `.MAI` files and move `aria_log*` files out of the data directory.
7. Do not delete InnoDB files such as `ibdata1` unless absolutely necessary.
8. Start MariaDB manually again and verify `ready for connections`.
9. Start it normally from XAMPP.
10. Run Laravel's database command again.

# Files You Normally Should NOT Delete

Avoid deleting these during routine recovery:

```text
C:\xampp\mysql\data\ibdata1
C:\xampp\mysql\data\ib_logfile0
C:\xampp\mysql\data\ib_logfile1
C:\xampp\mysql\data\uncladcollection\
C:\xampp\mysql\data\mysql\
```

These may contain or reference important database data.

# Healthy Startup Example

A healthy MariaDB startup should end approximately like this:

```text
InnoDB: 10.4.32 started
Plugin 'FEEDBACK' is disabled.
Server socket created on IP: '::'.
Reading of all Master_info entries succeeded
C:\xampp\mysql\bin\mysqld.exe: ready for connections.
Version: '10.4.32-MariaDB'  socket: ''  port: 3306
```

If you see `ready for connections`, the server itself is running.
