# Schedule A Backup

Ensure that a daily database backup is configured. If not, follow the steps below. 

1.  Navigate to **Configuration** in the top right corner
2. Under **Settings**, navigate to **Schedules**
3. Click the **Configurations** button and then click **Add a new Schedule**
4. Name the Schedule *DB Daily Backup*
5. Check the box to make it active
6. In the Action dropdown menu, select **Database Backup**
7. Under the **Type** dropdown, select **Network File System**
8. Name the file share depot
9. Enter your URI
10. Configure the **Timer Options** accordingly and set **Run** to **Daily**