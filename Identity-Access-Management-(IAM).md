IAM allows you to manage users and their level of access to the AWS console. 

**IAM provides the following features-**
1. Centralised control of your AWS account 
1. Shared access to your AWS account
1. Granular permissions 
1. Identity Federation (Active directory, Facebook, Linkedin, etc.)
1. Support MFA
1. Provide temporary access for users/devices and services where necessary
1. Allows you to set up your own password rotation policy 
1. Integrate with many AWS services 
1. Support PCI DSS compliance 

* **Users** - End Users such as people, employees of an organization, etc.
* **Groups** - A collection of users. Each user in the group will inherit the permissions of the group
* **Policy** - Policies are made up of documents, called policy document. These documents are in JSON format and they give permissions as to what a User/Group/Role will be able to do
* **Roles** - You create roles and then assign them to AWS resources

**Here are the learnings about IAM**  
* IAM is universal. It does not apply to regions at this time 
* The "root account" is simply the account that is created when first setting up your AWS account. It does have complete Admin access 
* New users have no permissions when first created. We need to explicitly assign the permissions to them 
* New users are assigned Access Key ID and Secret Access Keys when first created. These are completely optional. You only get to view these only once. If you lose them you have to regenerate them. 
* Always set up MFA for the root account for security purpose 
* You can create and customize your own password rotaion policies 