# Configuring LVM for standby CloudForms DB

## Purpose
Unfortunately, due to a [bug](https://bugzilla.redhat.com/show_bug.cgi?id=1425327) which will be fixed in CloudForms 4.2.3, the LVM configuration is not created automatically on the standby CloudForms database. 

### Instructions
These instructions assume a 50GB additional disk is attached to the disk that is designated the standby CloudForms DB. It also presumes that the primary CloudForms DB has been created previously. 

1. Follow the instructions found in [Section 2.4](https://access.redhat.com/documentation/en-us/red_hat_cloudforms/4.2/pdf/configuring_high_availability/Red_Hat_CloudForms-4.2-Configuring_High_Availability-en-US.pdf)
2. `ssh` to the appliance
3.  `lsblk` to verify the presence of a secondary disk
4. `fdisk /dev/sdb` (this assumes that the secondary disk is on sdb, which is likely the case)
5. Use option `n` within fdisk to create a new partition. The defaults are fine
6. `w` to write the new partition
7. `q` to quit fdisk
8. `partprobe`
9. `vgcreate vg_pg /dev/sdb1`
10. `lvcreate -l 12799 --name lv_pg vg_pg` - we use the extents option (`-l`) to use all of the available 50GB disk. This part will change based on your disk size
11. `mkfs -t xfs /dev/mapper/vg_pg-lv_pg`
12. `mount /dev/mapper/vg_pg-lv_pg /var/opt/rh/rh-postgresql95/lib/pgsql`
13. Use the following command If you are working on a hardened image`sudo setfacl -m u:postgres:rwx /var/opt/rh/rh-postgresql95/lib/pgsql`
14. Modify fstab with the following entry: `/dev/vg_pg/lv_pg /var/opt/rh/rh-postgresql95/lib/pgsql xfs                   rw,noatime        0        0`
15. Now complete the instructions in [Section 2.5](https://access.redhat.com/documentation/en-us/red_hat_cloudforms/4.2/pdf/configuring_high_availability/Red_Hat_CloudForms-4.2-Configuring_High_Availability-en-US.pdf)

The LVM configuration of the standby database now matches that of the primary database that was automatically configured. 

