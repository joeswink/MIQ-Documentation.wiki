Skip to content
Toggle navigation
This project

Search
 1
 0565fe843b58f37cf5929c0481af11c9?s=52&d=identicon
 fcs / fcs
Project Repository Issues 0 Merge Requests 0 Pipelines Wiki Settings
Roles and groups · Edit Page
New Page Page History Delete
Format
Content
Write
Preview


# Access Control

The mechanisms for controlling access, privileges, and visibility in CloudForms are Roles, Groups, and Tags. 
Each play a unique part in establishing the boundaries for users and their resources/services. 
 
# Tags
Tags are unique identifiers that can be associated with many different items in CloudForms. When tag filters are applied to User Groups, the members of the group will only be able to see items/resources with corresponding tags. This allows for granular access control and provides the ability to set boundaries between organizations, departments and teams. 

Tags also provide a mechanism for organizational visibility and provide the basis for establishing cost centers for chargeback. Resources can be tagged with project numbers, organization codes or any other distinguishing label giving users (with proper privileges) the ability to generate tag-driven reports. 

## Multiple Tags 
When using multiple tag categories, there is a logical AND between tags in multiple categories. This is probably best explained with an example. CloudForms comes with a default tag category called Environment with tags like Development and Production.

If the “Engineering” group, of which Joe Doe is a member, gets the additional tag Environment/Development, Joe will only see objects which have the Department/Engineering tag and the Environment/Development tag.  A VM tagged as Department/Engineering and Environment/Production will be hidden from Joe. 
[(1)](http://cloudformsblog.redhat.com/2016/10/13/using-tags-for-access-control/)

## Considerations for Super-Admin
Tag restrictions also apply to Super Administrators. If you restrict the visibility of a Super Administrator by assigning them tags, they will no longer see those objects which do not have matching tags. Since Super Administrators can always fix tag assignments or remove the tags for their group, they can restore full visibility, but it’s best to ensure you **NEVER LIMIT Super Administrators.**
[(2)](http://cloudformsblog.redhat.com/2016/10/13/using-tags-for-access-control/)

## Think Before You Tag
There are a few rules to follow when planning tags:

* Don’t use tags for information which is already available as an attribute for the object. For example, tagging all Windows VMs as Operating System Windows is in most cases not a good idea. Since this information is already stored in an VM attribute, you can use a filter to find all of the Windows VMs.
* Try to minimize the number of tags and tag categories. Having a large number of categories and tags makes things more complicated.
* Think before you add a new tag or tag category. Besides increasing the number of tags or tag categories, you will have to tag all of the objects already in CloudForms.
* Try to use auto tagging where possible. Instead of manually tagging objects, write Automate code to do this for you or make use of the CloudForms REST API.
[(3)](http://cloudformsblog.redhat.com/2016/10/13/using-tags-for-access-control/)

[Using Tags For Access Control - (1) (2) (3)](http://cloudformsblog.redhat.com/2016/10/13/using-tags-for-access-control/)

# Roles

Roles are a grouping of permissions and restrictions that dictate which of the CloudForms **product features** are visible/usable to a member of a group associated with a particular role. More than one group can have the same role assigned to it giving both groups the same level of permissions from a **product features** prospective. With the addition of tagging, 2 groups associated with the same role can have different views in CloudForms.

For example: A role called Self-Service-User has been created that grants permission to the service catalog for provisioning resources in AWS.  There are 2 teams that are responsible for 1 application each. There is a user group called **Team1** who's members manages the companies Web-Store-Front and a user group called **Team2** who's members manages the data-lake and analytics engine. Both Team1 and Team2 are assigned the Self-Service-User role. The Team1 group is allowed to see services tagged "WebStoreFront" and the Team2 group is allowed to see services tagged "MarketResearch". 

When designing In the service catalog, we create on catalog item that provisions 3 web servers, an ELB, and a database server. We tag this "WebstoreFront".  We then create another catalog item that provisions an extra large instance with a large amount of storage. We tag this "MarketResearch". 

By tagging these catalog items, we ensure that the members of each team are only able to provision the infrastructure necessary to perform their jobs.   

## CSRA-Admin

### Requirements: 
* Read and write privileges to the CloudForms system configuration
* Permission to view, launch, modify and terminate any cloud resources in any environment
* The only set of users with the privileges to add/remove users and modify the SAML authentication configuration; all other sets of users must obtain access by working within the FAA processes to be given access via FAA Active Directory

**Authentication Method:** Active Diretory (AD)

**AD Group association:** CSRA-Admins

**CloudForms Access Control Role:**
This Role is based on EvmRole-super_administrator which grants the highest privileges. 

## FAA-User

### Requirements:
* Permission to view, launch, modify, and terminate any cloud resource that has the intended tag
* No visibility into the Share Services VPC
* No visibility or access into the CloudForms system configuration
* All cloud services launched by users with this permission should be automatically tagged as intended
* No visibility into other FAA applications’ cloud services

**Authentication Method:** 
FAA MyAccess (SAMLv2)

**VM & Template Access Restriction:**
In the Role settings, there is an option to restrict access to VMs and Templates to Users and Groups. By setting this option to "Only User or Group Owned" we satisfy the requirement: "No visibility into other FAA applications’ cloud services."


**CloudForms Access Control Role:**
A custom role name FAA-User has been created and is based on EvmRole-user_self_service which provides a solid foundation for limited access beyond the self-service catalog. 
Additional privileges have been granted based on requirements and test cases. 

**Services:**
* My Services -> View All Services
* My Services -> Operate
 - Edit tags
 - Retire Services
* My Services -> Modify
 - Edit Services 
 - Reconfigure Services
 - Remove Services 

**Compute:**
* Clouds -> Instances -> Accordions
 - Images
 - Images by provider
 - Instances
 - Instances by provider
* Infrastructure -> Virtual Machines -> Accordions
 - Templates
 - VMs
 - VMs & Templates

**Configuration:**
* Configuration Management -> Ansible Tower Job Templates
 - View
* Operate
 - Edit tags
 - Create Service Dialog
* Configuration Management -> Configured Systems
 - View
* Operate
 - Edit tags
 - Provision Configured Systems
 - Refresh Providers

#### Edit Tags:
 The attribute "Edit Tags" does not give the user permission to modify or change the established tags. It allows authorized users to apply tags according to the service dialog. 







Markdown is supported  Attach a file
To link to a (new) page, simply type [Link Title](page-slug). More examples are in the documentation.
Commit message
jswink created page: ami sop
Save changes Cancel
  Clone repository
Faacmplab vpn
Fcs arc p procedures
Ami sop
Arc p faa cmp lab
Cloudforms configuration
Cloudforms instances
Configure ldap external auth and linking user groups
Configuring lvm for standby cloudforms db
Data center failover
Home
How to join a linux host to a domain
Promoting software and performing deployment
Requirements trace ability matrix and mapping
Restore vmdb from backup
Roles and groups