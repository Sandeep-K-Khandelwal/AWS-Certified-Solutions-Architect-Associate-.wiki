# S3
S3 provides developers and IT teams with secure, durable, highly-scalable object storage. Amazon S3 is easy to use, with a simple web services interface to store and retrieve any amount of data from anywhere on the web.

**Basics of S3**
* S3 is a safe place to store your files
* It is object-based storage. It allows you to upload files. It is not suitable to install an operating system. The file size could be from zero to 5 TB. There is unlimited storage  
* The data is spread across multiple devices and facilities 
* Files are stored in Buckets 
* S3 is a universal namespace. That is, names must be unique globally. When you view your buckets you view them globally but you can have buckets in individual regions
* When you upload a file into S3, you will receive an HTTP 200 code if the upload was successful. 
* You can turn on MFA delete and encryption on S3 objects
* You can change the storage class and encryption of our objects on the fly 


**S3-Objects** - S3 is Object-based. Think of objects just as files. Objects consist of the following - 
* Key - This is simply the name of the object
* Value - This is simply the data and is made up of a sequence of bytes
* Version ID - Important for versioning 
* Metadata - Data about data like TAGS etc
* Subresources
  * Access Control Lists
  * Torrent

**How does data consistency work for S3**
* Read after Write consistency for PUTS of new objects. If you write a new file and read it immediately afterward, you will be able to view that data
* Eventual consistency for overwrite PUTS and DELETES (can take some time to propagate). If you update an existing file or delete a file and read it immediately, you may get the older version, or you may not. Basically, changes to objects may take a little bit of time to propagate

**S3 has the following features**
* **S3 Storage Classes**

| S3 Storage Class | Description | Designed for Durability | Designed for availability | First-byte latency | 
| --- | --- | --- | --- | --- |
| S3 Standard | Stored redundantly across multiple devices in multiple facilities, and is designed to sustain the loss of two facilities concurrently | 99.999999999% | 99.99% | milliseconds | 
| S3 Standard - IA| For data that is accessed less frequently, but required rapid access when needed. Lower fees than standard S3, but you are charged a retrieval fee  | 99.999999999% | 99.9% | milliseconds | 
| S3 One Zone - IA | For where you want a lower cost option for infrequently accessed data, but do not require multiple availability zone data resilience | 99.999999999% | 99.5% | milliseconds | 
| S3 Intelligent Tiering | Designed to optimize costs by automatically moving data to the most effective access tier, without performance impact or operational overhead | 99.999999999% | 99.9% | milliseconds | 
| S3 Glacier | S3 Glacier is a secure, durable, and low-cost storage class for data archiving. You can reliably store any amount of data at costs that are competitive or cheaper than on-premise solutions. Retrieval times configurable from minutes to hours | 99.999999999% | N/A | Select Minutes or Hours| 
| S3 Glacier Deep Archive | This is the lowest cost storage class where the retrieval time of 12 hours is acceptable | 99.999999999% | N/A | Select Hours | 

**S3 charges** - You are charged for S3 in the following ways 
* Storage - The amount of storage 
* Requests and Data retrievals - Number of requests 
* Storage Management Pricing - Storage Tier 
* Data Transfer Pricing 
* Transfer Acceleration - It enables the fast, easy, and secure transfer of files over long distances between your end-users and the S3 bucket. It takes advantage of Amazon CloudFront's globally distributed edge locations. As the data arrived at an edge location, data is routed to Amazon S3 over an optimized network path. 
S3 Transfer Acceleration utilises the CloudFront Edge Network to accelerate your uploads to S3. Instead of uploading directly to your S3 bucket, you can use a distinct URL to upload directly to an edge location which will then transfer that file to S3 using Amazon backbone network. You will get a distinct URL to upload.
* Cross-Region Replication Pricing - Automatically replicate objects from one region to another region for high availability 
  * Versioning must be enabled on both the source and destination buckets to setup the cross-resgion replication 
  * Files (and all their existing versions) in an existing bucket are not replicated automatically when replication is turned on. All subsequent updated files will be replicated automatically after the replication is turned on
  * Deleting individual versions or delete markers will not be replicated

**Restricting bucket access**
* Bucket policies - Applies across the whole bucket 
* Object policies - Applies to individual files
* IAM policies to Users and Groups - Applies to Users and Groups 

**S3 Pricing Tiers** - Here is the S3 tiers listed based on their price 
1. S3 Standard
1. S3 - IA
1. S3 - Intelligent Tiering 
1. S3 One Zone - IA
1. S3 Glacier 
1. S3 Glacier Deep Archive 

**S3 Security** - By default, all newly created buckets are PRIVATE. You can set up access control to your buckets using;
* Bucket Policies - Used to setup access at the Bucket level
* Access Control Lists - Used to setup access at the individual object level

S3 buckets can be configured to create access logs that log all requests made to the S3 bucket. This can be sent to another bucket and even another bucket in another account.

**S3 Encryption** - 
* Encryption in Transit is achieved by SSL/TLS
* Encryption At Rest (Server Side) is achieved by - 
  * S3 Managed Keys - SSE-S3
  * AWS Key Management Service, Managed Keys - SSE-KMS
  * Server-Side Encryption With Customer Provided Keys - SSE-C
* Client Side Encryption - Client can also encrypt and upload the objects to S3

**S3 Versioning** - Using versioning with S3
* Stores all versions of an object (including all writes and even if you delete an object)
* Great backup tool
* Once enabled, Versioning cannot be disabled, only suspended
* Integrates with Lifecycle rules
* Versioning's MFA Delete capability, which uses MFA, can be used to provide an additional layer of security 
* When the object becomes public, it doesn't make all versions of that object Public. The specific versions have to made Public explicitly to access them

**S3 Lifecycle management**
* Automates moving your objects between the different storage tiers
* Can be used in conjunction with versioning 
* Can be applied to the current versions and previous versions 

**S3 Lock Policies**
* Use S3 Object Lock to store objects using a write once, read many (WORM) model
* Object locks can be on individual objects or applied across the bucket as a whole 
* Object local comes into two modes:
  * Governance mode - with governance mode, users can't overwrite or delete an object version or alter its lock settings unless they have special permissions
  * Compliance mode - with compliance mode, a protected object version can't be overwritten or deleted by any user, including the root user in the AWS account 

**S3 Glacier Vault Lock** - allows you to easily deploy and enforce compliance controls for individual S3 Glacier vaults with a Vault Lock Policy. You can specify controls such as WORM in a Vault Lock policy and lock the policy from future edits. Onc locked, the policy can no longer be changed. 

**S3 Performance** - 
 * The S3 prefix is the directory hierarchy between the bucket name and the object itself. In the example `mubucketname/folder1/subfolder1/myfile.png`, `/folder1/subfolder1` is the prefix 
 * You can achieve a high number of requests: 3500 PUT/COPY/POST/DELETE and 5500 GET/HEAD requests per second per prefix 
 * You can get better performance by spreading your reads across different prefixes. For example, if you are using two prefixes, you can achieve 11000 requests per second
 * if you are using SSE-KMS to encrypt your objects in S3, you must keep in mind the KMS limits - 
    * Uploading/downloading will count towards the KMS quota 
    * Region-specific quota. However, it's other 55000, 10000 or 30000 requests per second 
    * Currently, you can not request a quota increase for KMS
 * Use **multipart uploads** to increase performance when uploading files to S3. Should be used for any files over 100 MB and must be used for any file over 5 GB.
 * Use **S3 byte-range fetches** to increase performance when downloading file from S3

**S3 Select** -
 * S3 Select is used to retrieve only a subset of data from an object by using simple SQL expressions
 * Get data by rows or columns using simple SQL expressions
 * Save money on data transfer and increase data speed

**Glacier Select** - Same as S3 select but works on the objects stored in Glacier 

# AWS Organizations
* AWS Organizations is an account management service that enables you to consolidate multiple AWS accounts into an organization that you create and centrally manage
* Advantages of Consolidated billing 
  * One bill per AWS account 
  * Very easy to track charges and allocate costs 
  * Volume pricing discount 
* Best practices with AWS Organizations 
  * Always enable MFA on the root account
  * Always use a strong and complex password on the root account 
  * Paying account should be used for billing purposes only, Do not deploy resources into the paying account 
  * Enable/Disable AWS Services using Service Control Policies (SCP) either on OU (Organization Unit) or on individual accounts 

# Sharing S3 buckets between accounts
three different ways to share S3 buckets across accounts 
  * Using Bucket Policies & IAM (applies across the entire bucket). Programmatic access only 
  * Using Bucket ACLs & IAM (individual objects). Programmatic access only 
  * Cross account IAM Roles. Programmatic and console access 

# AWS DataSync
  * Used to move **large amounts** of data from on-premises to AWS
  * Used with **NFS** and **SMB** compatible file systems
  * Replication can be done hourly, daily, or weekly
  * Install the **DataSync agent** to start the replication 
  * Can also be used to replicate from **EFS** to **EFS**

# AWS Snowball
* Snowball is a petabyte-scale data transport solution that uses secure appliances to transfer large amounts of data into and out of AWS
* Using Snowball addresses common challenges with large-scale data transfers including high network costs, long transfer times, and security concerns
* Transferring data using Snowball is simple, secure, fast, and can be as little as one-fifth the cost of a high-speed network
* Snowball comes in wither 50TB or 80TB size 
* Once the data transfer job is processed and verified, AWS performs a software erasure of the Snowball appliance  

# AWS Snowball Edge

* AWS Snowball Edge is a 100TB data transfer device with on-board storage and **compute** capabilities 
* You can use Snowball Edge to move large amounts of data into and out of AWS, as temporary storage for a large amount of datasets, or to support local workloads in remote or offline locations  

# AWS Snowmobile
* AWS Snowmobile is an Exabyte-scale data transfer service used to move large amounts of data to AWS
* You can transfer up to 100 PB per Snowmobile, a 45-foot long ruggedized shipping container, pulled by a semi-trailer truck
* Snowmobile makes it easy to move a massive volume of data to the Cloud, including video libraries, image repositories, even a complete data center migration
* Transferring data with Snowmobile is secure, fast, and cost-effective 

Snowball can import to S3 and can export from S3.

# AWS Storage Gateway
* AWS Storage Gateway is a service that connects an on-premises software appliance with cloud-based storage to provide seamless and secure integration between an organization's on-premise IT environment and AWS's storage infrastructure. The service enables you to securely store data in the AWS cloud for scalable and cost-effective storage
* AWS Storage Gateway's software appliance is available for download as a VM image that can be installed on a host in a data center 
* Physical storage gateway appliances are also available 
* File Gateway - For flat files, stored directly into S3 
* Volume Gateway 
  * Stored Volumes - Entire dataset is stored onsite and asynchronously backed up to S3
  * Cached Volumes - Entire dataset is stored on S3 and the most frequently accessed data is cached on site
* Gateway Virtual Tape Library - For tapes

# AWS Athena
* Athena is an interactive query service 
* It allows you to query data stored in S3 using standard SQL 
* Serverless
* Commonly used to analyze log data stored in S3

# AWS Macie
* Macie uses AI to analyze data in S3 and helps identity PII (Personal Identifiable Information)
* Can also be used to analyze CloudTrail  logs for PII suspicious activity 
* Includes Dashboard, Reports, and Alerting
* Great for PCI-DSS compliance and to prevent identity theft 