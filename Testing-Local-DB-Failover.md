# Testing Database Failover

1. Simulate  a failure by stopping the database on the primary server
       * systemctl stop rh-postgresql95-postgresql
2. Run following command to check status of database
      * systemctl status rh-postgresql95-postgresql
3. Check the appliance console summary screen for the primary database. If configured
correctly, the CFME Database value in the appliance console summary should have
switched from the hostname of the old primary database to the hostname of the new primary
on all engine appliances.

# Reintroducting the Failed Node

1. Stop the local pgsql service:
      * systemctl stop $APPLIANCE_PG_SERVICE
2. Run pg_rewind on the failed primary server as the **postgres** user. 
      * pg_rewind -D $APPLIANCE_PG_DATA --source-server="host=
<new_master_ip> user=root password=<db_password>
dbname=vmdb_production"

3. Add the following lines for standby configuration to the /etc/repmgr.conf file:
     * failover=automatic
     * promote_command='repmgr standby promote'
     * follow_command='repmgr standby follow'
     * logfile=/var/log/repmgr/repmgrd.log
4. Copy over /var/lib/pgsql/.pgpass from the new primary server to the failed primary
server.
5. Run repmgr standby follow as the postgres user on the failed primary server to add
it as a standby server:
     * repmgr -f /etc/repmgr.conf -D $APPLIANCE_PG_DATA -h
<new_master_ip> -U root -d vmdb_production standby follow
6. Start and enable repmgrd for automatic failover:
     * systemctl start rh-postgresql95-repmgr && systemctl enable rhpostgresql95-repmgr
 