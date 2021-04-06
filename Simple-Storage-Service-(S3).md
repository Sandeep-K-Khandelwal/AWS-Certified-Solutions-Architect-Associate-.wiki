# What is S3
S3 provides developers and IT teams with secure, durable, highly-scalable object storage.
* S3 is **object-based** i.e. it allows you to upload files
* Files can be from 0 bytes to 5 TB
* There is unlimited storage
* Files are stored in Buckets 
* **S3 is a universal namespace**. that is, names must be unique globally
* Not suitable to install an operating system on
* Successful uploads will generate a 200 HTTP status code
* Bucket names share a common namespace. You cannot have the same bucket name as someone else
* When you view your buckets you view them globally but you can have buckets in individual regions 

# The key fundamentals of S3 are
S3 is object-based storage. An object consists of 
* Key (This is simply the name of the object)
* value (This is simply the data and is made up of a sequence of bytes)
* Version ID (Important for versioning) 
* Metadata (Data about the data you are storing)
* Subseresources
  * Access Control lists
  * Torrent 

# S3 features
* Tiered storage available
* Lifecycle management 
* Versioning 
* Encryption
* MFA delete
* Secure your data using Bucket policies using Access Control Lists and Bucket Policies 

# S3 charges - You are charged based on - 
* Storage
* Requests
* Storage Management Pricing 
* Data Transfer Pricing 
* Transfer Acceleration
* Cross-Region Replication pricing 

# How does data consistency works for S3
* Read after Write consistency for PUTS of new objects
* Eventual consistency for overwrite PUTS and DELETES (can take some time to propagate)

# S3 storage classes
* S3 standard - Stored redundantly across multiple devices in multiple availability zones, and designated to sustain the loss of 2 availability zones concurrently 
* S3 IA (Infrequently accessed) - For data that is accessed less frequently, but requires rapid access when needed. Lower fee than S3, but you are charged a retrieval fee 
* S3 One Zone - IA - For where you want a lower-cost option for infrequently accessed data, but do not require multiple availability zone data resilience 
* S3 Intelligent tiering - Designed to optimize costs by automatically moving data to the most effective access tier, without performance impact or operational overhead 
* S3 Glacier - S3 Glacier is a secure, durable, and low-cost storage class for data archiving. Retrieval times configurable from minutes to hours. 
* S3 Glacier Deep Archive - S3 Glacier Deep Archive is Amazon S3's lowest-cost storage class where the retrieval time of 12 hours is acceptable

# S3 pricing tiers
Here is the list of S3 tiers in the order of higher to lower price
1. S3 standard
1. S3 IA (Infrequently accessed)
1. S3 Intelligent tiering
1. S3 One Zone - IA
1. S3 Glacier
1. S3 Glacier Deep Archive

# Restriting Bucket Access
By default, all newly created buckets are PRIVATE. You can set up access control to your bucket using - 
* Bucket Policies - Applies across the entire bucket
* Object policies (Access Control Lists) - Applies to individual files
* IAM Policies to Users and Groups - Applies to Users and Groups

S3 buckets can be configured to create access logs that log all requests made to the S3 bucket. This can be sent to another bucket in the same AWS account and even another bucket in another account.

# S3 Encryption
Encryption can be applied at the Bucket level or at an individual level
* Encryption in Transit is achieved by SSL/TLS 
* Encryption at Rest (at Server side) is achieved by 
  * S3 Managed keys(SSE-S3) - AWS manage the keys 
  * AWS Key Management Service, Managed Keys (SSE-KMS) - Customer and AWS both manage the keys using KMS service
  * Server-Side Encryption with Customer Provide Keys (SSE-C) - The customer manages the keys completely and provides them to AWS
* Client-Side Encryption - Client encrypts the data and upload it to S3

# S3 Versioning 
* Versioning stores all versions of an object (including all writes even if you delete an object)
* Great backup tool
* Once enabled, **versioning cannot be disabled**, only suspended
* Integrates with **lifecycle** rules
* Versioning **MFA delete capability**, which used multi-factor authentication, can be used to provide an additional layer of security 
* Once an object becomes public then only that object becomes public and other versions of that file don't become public automatically. We need to make the object version public explicitly if we want to make it public
* When an object is deleted, only the delete marker is added and the original object remains in the versioning. We can recover the file by deleting the delete marker
* We need to delete individual versions explicitly 

# S3 Lifecycle management 
* Automates moving your objects between the different storage tiers 
* Can be used in conjunction with versioning  
* Can be applied to the current version and previous versions 
  
# S3 Lock policies and Glacier Vault Lock
* Use **S3 Object Lock** to store objects using a write-once read many (WORM) mode
* S3 Object Lock can be on individual objects or **applied across the bucket** as a whole 
* Objects lock comes in two modes:
  * Governance mode - Users can't overwrite or delete an object version or alter its lock settings unless they have special permissions
  * Compliance mode - A protected version can't be overwritten or deleted by any user, including the root user in your AWS account 
* **S3 Glacier Vault Lock** allows you to easily deploy and enforce compliance controls for individual Glacier vaults with a Vault lock policy. You can specify controls such as WORM in a Vault Lock policy and lock the policy from future edits. Once locked, the policy can no longer be changed 

# S3 Performance
* S3 Prefix
  * `/mybucketname/folder1/folder2/file.jpg`. **It has prefix `/folder1/folder2/`**
  * You can achieve a high number of requests: **3,500 PUT/COPY/POST/DELETE** and **5.500 GET/HEAD** requests per second per-prefix
  * You can get better performance by spreading your read across different prefixes. For example, if you are using **two prefixes**, you can achieve **11,000 requests per second**
* SSE-KMS
  * If you are using SSE-KMS to encrypt your objects in S3, you must keep in mind the KMS limits 
  * Uploading/downloading will count toward the **KMS quota**
  * Region-specific, however, it's either **5,500 10,000 or 30,000** requests per second 
  * Currently, you **cannot** request a quota increase for KMS
* Multipart upload
  * Use **multipart uploads** to increase performance when **uploading files** to S3
  * Should be used for any files **over 100MB** and must be used for any file **over 5 GB**
* S3 byte-range fetch
  * Use **S3-byte range fetches** to increase performance when **downloading files** from S3

# S3 Select and Glacier Select
  * S3 select is used to **retrieve only a subset of data** from an object using simple SQL expressions 
  * Get data by rows or columns using simple SQL expressions 
  * Save money on **data transfer** and increase speed 
  * Glacier select is similar to S3 select but it retrieves the data from the Glacier

# AWS Organizations
AWS Organizations is an account management service that enables you to consolidate multiple AWAS accounts into an organization that you create and centrally manage. This can help to track changes and allocate costs into multiple accounts and get a volume pricing discount. 
  * Always enable multi-factor authentication on the root/master account
  * Always use a strong and complex password on the root/master account 
  * Paying account should be used for billing purposes only. Do not deploy resources into the paying (root/master) account
  * Enable/Disable AWS services using Service Control Policies (SCP) either on OU or on individual accounts 

# Sharing S3 Buckets Between Accounts 
Three different ways to share S3 buckets across accounts 
  * Using Bucket Policies and IAM (applies across the entire bucket). Programmatic Access Only
  * Using Bucket ACLs & IAM (Individual objects). Programmatic Access Only
  * cross-account IAM Roles. Programmatic and Console access
  
# Cross Region Replication 
Once turned on, the objects from one bucket are replicated from one region to another automatically. It is useful for the data replication 
  * Versioning must be enabled in both the source and destination buckets
  * Files already in an existing bucket are not replicated automatically when Cross-region replication is turned on
  * All subsequently updated files will be replicated automatically 
  * The permission of files from source to destination bucket is not replicated
  * The versions are not replicated
  * Delete markers are not replicated
  * Deleting individual versions or delete markers will not be replicated 
  * Cross-region replication can happen with buckets in different AWS accounts 
 
# S3 Transfer Acceleration
It enables the fast, easy, and secure transfer of files over long distances between your end-users and the S3 bucket. Transfer acceleration takes advantage of Amazon CloudFront's globally distributed edge locations. As the data arrives at an edge location, data is routed to Amazon S3 over an optimized network path. 

# AWS DataSync
  * Used to move a **large amount** of data from on-premises to AWS
  * Used with **NFS-** and **SMB-compatible** file systems
  * **Replication** can be done hourly, daily, or weekly
  * Install the **DataSync agent** to start the replication
  * Can be used to replicate **EFS** to **EFS**

# AWS CloudFront
A Content Delivery Network (CDN) is a system of distributed servers (network) that deliver webpages and other web content to a user based on the geographic locations of the user, the origin of the webpage, and a content delivery server. 
  * Edge location - This is the location where the content will be cached. This is separate from an AWS Region/AZ
  * Origin - This is the origin of all the files that the CDN will distribute. This can be an S3 bucket, an EC2 instance, an Elastic Load Balancer, or Route53
  * Distribution - This is the name given to the CDN which consists of a collection of Edge locations 
     * Web Distribution - Typically used for websites
     * RTMP - Used for media streaming 
  * Amazon CloudFront is an Amazon CDN that can be used to deliver your entire website, including dynamic, static, streaming, and interactive content using a global network of edge location. Requests for your content are automatically routed to the nearest edge locations, so content is delivered with the best possible performance.
  * Edge locations are not just READ only - you can write to them too
  * Objects are cached for the life of TTL (Time to To Live)
  * You can invalidate the cached objects, but you will be charged 
 
# CloudFront signed URLs or signed cookies
  * A signed URL is for individual files. 1 URL = 1 file
  * A signed cookie is for multiple files. 1 cookie = multiple files
  * When we create a signed URL or signed cookie then we attach a policy. The policy can include URL expiration, IP ranges, trusted signers
  * If your origin is EC2 then use CloudFront signed URL/cookie

# S3 signed URL
  * Issues a request as the IAM user who creates the resigned URL
  * has a limited lifetime
  * If your origin is S3 then use S3 signed URL

# AWS Snowball
Snowball is a petabyte-scale data transport solution that uses secure appliances to transfer large amounts of data into and out of AWS. Using Snowball addresses common challenges with large-scale data transfers including high network costs, long transfer times, and security concerns. Transferring data with Snowball is simple, fast, secure, and can be as little as one-fifth the cost of high-speed internet. Snowball comes in either a 50TB or 80TB size. Once the data transfer job has been processed and verified, AWS performs a software erasure of the Snowball appliance.

# AWS Snowball Edge
AWS Snowball Edge is a 100TB data transfer device with on-board storage and computes capabilities. You can use Snowball Edge to move large amounts of data into and out of AWS, as a temporary storage tier for large local datasets, o to support local workloads in remote of offline locations.

# AWS Snowmobile
AWS Snowmobile is an Exabyte-sale data transfer service used to move extremely large amounts of data to AWS. You can transfer up to 100OPB of data per Snowmobile, a 45-foot long ruggedized shipping container, pulled by a semi-trailer truck.

# Storage Gateway
A storage gateway is a service that connects an on-premises software appliance with cloud-based storage to provide seamless and secure integration between an organization's on-premises IT environment and AWS's storage infrastructure. 
* File Gateway - For flat files, stored directly to S3
* Volume Gateway 
  * Stored volumes - Entire Dataset is stored on-site and is asynchronously backed up to S3
  * Caches volumes - Entire dataset is stored on S3 and the most frequently accessed data is cached on site
* Gateway Virtual Tape Library - For tapes

# Athena vs Macie
* Athena
  * Athena is an interactive query service
  * It allows you to query data located in S3 using SQL
  * Serverless
  * Commonly used to analyze log data stored in S3
* Macie
  * Macie uses AI to analyze data in S3 and helps identify PII
  * Can also be used to analyze CloudTrail logs for suspicious API activity 
  * Included Dashboards, Reports, and Alerting
  * Great for PCI-DSS compliance and preventing ID theft





