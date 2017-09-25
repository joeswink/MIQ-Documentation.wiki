# This page will outline how to configure LDAP External Authentication and how to link an Active Directory group to a CloudForms group

## LDAP Configuration 
### You will need the following:
* Domain Controller names
* LDAP port, if a custom port is used
* Full domain name
* A domain admin account to use as Bind DN

### Follow these steps:
1. Log in to the appliance with super admin privileges
2. Click on **Configuration** in the **Appliance menu** in the top right corner
3. In the **Settings** menu, click on your UI server
4. Click the **Authentication** tab
5. In the **Mode** dropdown, click **LDAP**
6. Enter **LDAP Host Names** or IPs
7. Leave **LDAP Port** default unless you are using a custom port
8. In the **User Type** dropdown, click **SAM Account Name**
9. Enter the **Domain Prefix**
10. Enter the **User Suffix**
11. In the **Role Settings** section, Check the box for  **Get User Groups from LDAP**
12. Enter **Base DN**. Example: dc=faacmplab,dc=local
13. Enter **Bind DN**. Example: z-ansible@faacmplab.local
14. Enter the **Bind Password** for the **Bind DN User**
15. Validate and save


## Link Active Directory group to CloudForms group

### Follow these steps:
1. Click on the **Access Control** menu
2. Under the region you are working with, click **Groups**
3. Click **Configuration** and **Add a new Group**
4. Under description, click check the box for **Look up LDAP Groups**
5. In the **Roles** dropdown, click the CloudForms Role you want to associate
6. In the **Project/Tenant** dropdown, click the appropriate Tenant
7. Enter the **User to Look Up**. Be sure to look up a user that is a member of the AD group you wish to link
8. Enter the **User Name** and **Password** for the a domain admin user (the Bind DN user should work)
9. Click **Retrieve**. This will cause a new dropdown menu to appear. 
10. In the **LDAP Groups for User**, click the group you want to associate with the CloudForms Role chosen below.
11. Click **Add**

## Log in with Active Directory User Name
The next time you log in, use your AD user name and password. You do not have to specify the domain. 






