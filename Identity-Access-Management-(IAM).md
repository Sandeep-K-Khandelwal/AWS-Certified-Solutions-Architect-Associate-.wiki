IAM allows you to manage users and their level of access to the AWS. 

**IAM offers the following features** - 
* Centralised control of your AWS account 
* Shared access to your AWS account 
* Granular permissions 
* Identity Federation (including Active Directory, Facebook, Linkedin etc.)
* Multifactor Authentication 
* Provide temporary access for users/devices and services where necessary 
* Integrate with many different AWS services 
* Support PCI DSS compliance 
* IAM is universal. It does not apply to regions at this time.
* The "root account" is simply the account created when first set up the AWS account. It has complete Admin access.
* New users have no permissions when first created 
* New users can have console access or programmatic access (Access Key ID & Secret Access Keys) when first created. Users can have either of those or both of them.
* User name and password are used to access the AWS console. Access Key ID & Secret Access Keys are used to access AWS programmatically like using API or command line.
* Access Key ID & Secret Access Keys can be viewed only when the user is first created. if you lose them, you have to regenerate them hence keep them in a safe place.
* Always set up MFA on the root account as the root account has full privilege. 
* You can create and customize your own password rotation policies. 

**IAM entities**
* **Users** - End users such as people, employees of an organization etc. 
* **Groups** - A collection of users. Each user in the group will inherit the permission of the group 
* **Policies** - Policies are made up of documents, called policy documents. These documents are in a format called JSON and they give permissions as to what a user/Group/Role is able to
* **Role** - You create the role and assign them to AWS resources  