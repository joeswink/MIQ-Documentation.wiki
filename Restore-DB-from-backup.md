# Restore Database from Backup

The production CFME Database stores daily backups at the following location:

NFS Mount Point: nfs://

1. Save the database backup file as /tmp/evm_db.backup. CloudForms Management Engine looks specifically for this file when restoring a database from a backup.
2. Log in to the black appliance console with a user name of admin and the default password. The Appliance Summary Screen displays.
3. Press Enter to manually configure settings.
4. Enter 11 to Stop Server Processes. Stop the process on all servers that connect to this VMDB.
5. Enter Y to confirm.
6. After all processes are stopped, press Enter to return to the menu.
7. Press Enter again to manually configure settings.
8. Enter 8 to select Restore Database From Backup. If connections are open, the server may still be shutting down. Wait a minute and try again.
9. Enter y to keep the database backup after restoring from it. Enter n to delete it.
10. Press Y to confirm.
11. After the backup completes, press Enter to return to the menu.
12. Press Enter again to manually configure settings.
13. Enter 12 to Start Server Processes.
14. Enter Y to confirm.
