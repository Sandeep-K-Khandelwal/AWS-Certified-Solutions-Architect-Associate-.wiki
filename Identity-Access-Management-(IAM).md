* IAM is universal. It does not apply to regions at this time.
* The "root account" is simply the account created when first set up the AWS account. It has complete Admin access.
* New users have no permissions when first created 
* New users can have console access or programmatic access (Access Key ID & Secret Access Keys) when first created. Users can have either of those or both of them.
* User name and password are used to access the AWS console. Access Key ID & Secret Access Keys are used to access AWS programmatically like using API or command line.
* Access Key ID & Secret Access Keys can be viewed only when the user is first created. if you lose them, you have to regenerate them hence keep them in a safe place.
* Always set up MFA on the root account as the root account has full privilege. 
* You can create and customize your own password rotation policies. 