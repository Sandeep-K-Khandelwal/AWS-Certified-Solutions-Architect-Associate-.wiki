### Amazon Relational databases (RDS) - OLTP
#### Microsoft SQL Server
#### Oracle
#### MySQL Server
#### PostgreSQL
#### Amazon Aurora
* Amazon Aurora is a MySQL and PostgreSQL-compatible relational database engine that combines the speed and availability of high-end commercial databases with the simplicity and cost-effectiveness of open source databases <be>
* Amazon Aurora provides up to five times better performance than MySQL and three times better than PostgreSQL databases at a much lower price point, whilst delivering similar performance and availability 
* Things to know about Aurora: 
  * Start with 10GB, scales in 10GB increments to 64TB (storage autoscaling) 
  * Compute resources can scale up to 32vCPUs and 244 GB of memory 
  * 2 copies of your data are contained in each availability zone, with a minimum of three availability zones. Total 6 copies of your data
* Scaling Aurora
  * Aurora is designed to transparently handle the loss of up to two copies of data without affecting database write availability and up to three copies without affecting read availability 
  * Aurora storage is also self-healing. Data blocks and disks are continuously scanned for errors and repaired automatically 
* Three types of Aurora replicas:
  * Aurora Replicas - Currently 15 
  * MySQL Read Replicas - Currently 5
  * PostgreSQL - Currently 1
* Backups
  * Automated backups are always enabled on Amazon Aurora DB instances. BAckups do not impact database performance 
  * You can also take snapshots with Aurora. This also does not impact performance 
  * You can share Aurora snapshots with other AWS accounts 
* Amazon Aurora Serverless - This is an on-demand, auto-scaling configuration for the MySQL-compatible and PostgreSQL-compatible editions of Amazon Aurora. An Aurora serverless DB cluster automatically starts up, shuts down, and scales capacity up or down based on your applications, needs. Aurora Serverless provides a relatively simple, cost-effective option for infrequent, intermittent, or unpredictable workloads 

#### MariaDB

### Amazon NoSQL Database
* DynamoDB

### Amazon Datawarehouse solution (OLAP) - It is used for Business Intelligence or Data Warehousing
#### Redshift
Amazon Redshift is a fast and powerful, fully managed, petabyte-scale data warehouse service in the cloud. Customers can start small just 0.25 USD per hour with no commitments or upfront costs and scale to a petabyte or more for 1000USD per terabyte per year, less than a tenth of most other data warehousing solutions. Redshift can be configured as follows:
* Single Node (160GB)
* Multi-Node
  * Leader node - Manages client connections and received queries 
  * Compute Node - Store data and perform queries and computations. Can have upto 128 compute nodes

Redshift uses Columnar data stores that can be compressed much more than row-based data stores because similar data is stored sequentially on disk. Amazon Redshift employs multiple compression techniques and can often achieve significant compression relative to traditional relational data stores. In addition, Amazon Redshift doesn't require indexes or materialized views, and so uses less space than traditional relational database systems. When loading data into an empty table Amazon Redshift automatically samples your data and selects the most appropriate compression scheme. 

Massively Parallel Processing (MPP): Amazon Redshift automatically distributes data and query load across all nodes. Amazon Redshift makes it easy to add nodes to your data warehouse and enables you to maintain fast query performance as your data warehouse grows. 

Backups:
* Enabled by default with a 1 day retention period
* Maximum retention period is 35 days
* Redshift always attempts to maintain at least three copies of your data (the original and replica on the compute nodes and a backup in Amazon S3)
* Redshift can also asynchronously replicate your snapshots to S3 in another region for disaster recovery 

Pricing:
* Compute Node Hours - Total number of hours you run across all tour compute nodes for the billing period. ou are billed for 1 unit per node per hour, so a 3-node data warehouse cluster running persistently for an entire month would incur 2,160 instance hours. You will not be charged for leader node hours; only compute nodes will incur charges 
* Will be charged for the backup
* Data transfer (only within a PC, not outside it)

Security Considerations:
* Encrypted in transit using SSL
* Encrypted at rest using AES-256 encryption 
* By default Redshift takes care of key management. However, you can manage your keys using HSM or AWS Key Management Service 

Redshift Availability:
* Currently only available in 1 AZ, you can't enable multi-AZ
* Can restore snapshots to new AZs in the event of an outage 

### Amazon Caching Solution - Elasticache. It is used to speed up the performance of existing databases and we application(frequent identical queries)
Elasticache is a web service that makes it easy to deploy, operate and scale an in-memory cache in the cloud. The service improves the performance of web applications by allowing you to retrieve information from fast, managed, in-memory caches, instead of relying entirely on slower disk-based databases. <br>
Elasticache supports two open-source in-memory caching engines:

* Memcached
* Redis
  * Redis is Multi-AZ
  * You can do backups and restores of Redis 

### Amazon RDS points
* RDS runs on Virtual machines
* You can not log in to the operating systems of the Database
* Patching of RDS operating system and database itself is Amazon's responsibility 
* RDS is not serverless (only Aurora is the exception)

### Backups with RDS
There are two different types of backups for RDS
* Automated backups - 
Automated backups allow you to recover your database to any point in time within a "retention period". The retention period can be between one and 35 days. Automated backups will take a full daily snapshot and will also store transaction logs throughout the day. When you do a recovery, AWS will first choose the most recent daily backup, and then apply transaction logs relevant to that day. This allows you to do a point in time recovery down to a second, within the retention period.<br> 
Automated backups are enabled by default. The backup data is stored in S3 and you get free storage space equal to the size of your database. So if you have an RDS instance of 10GB, you will get 10GB worth of storage. <br> 
Backups are taken within a defined window. During the backup window, storage I/O may be suspended while your data is being backed up and you may experience elevated latency.
* Database snapshots - DB snapshots are done manually (i.e. they are user-initiated). They are stored even after you delete the original RDS instance, unlike automated backups. <be> 

### Restoring backups
Whenever you restore either an Automatic backup or a manual snaphot, the restored version of the database will be a new RDS instance with a new DNS endpoint. 

### Encryption At Rest
Encryption at rest is supported by the following-
* MySQL
* Oracle
* SQL Server
* PostgreSQL
* MariaDB
* Aurora
Encryption is done using the AWS Key Management Service (KMS). Once your RDS instance is encrypted, the data stored at rest in the underlying storage is encrypted, as are its automated backups, read replicas, and snapshots. 

### What is Multi-AZ
Multi-AZ allows you to have an exact copy of your production database in another Availability Zone. AWS handles the replication for you, so when your production database is written to, this write will automatically be synchronized to the standby database. <br>
In the event of planned database maintenance, DB instance failure, or an availability zone failure, Amazon RDS will automatically fail over to the standby so that the database operations can resume quickly without administrative intervention. No DNS endpoint change is required<br>
Multi-AZ is for disaster recovery only. It is not primarily used for improving performance. For performance improvement, you need to have read replicas. It is available for the following databases-
* SQL Server
* Oracle
* MySQL Server
* PostgreSQL
* MariaDB
You can force a failover from one AZ to another by rebooting the RDS instance 

### Read Replicas
Read replicas allows you to have a read-only copy of our production database. This is achieved by using asynchronous replication from the primary RDS instance to the read replica. You use read replicas primarily for very read-heavy database workloads. Read replicas is available for the following databases-

* MySQL Server
* PostgreSQL
* MariaDB
* Oracle
* Aurora

The point about Read replicas
* It is used for the scaling and not for the disaster recovery
* Must have automatic backups turned on in order to deploy a read replica 
* You can have up to 5 read replica copies of any database
* You can have read replicas of read replicas (but watch out for the latency) 
* Each read replica will have its own DNS endpoint
* You can have read replicas that have Multi-AZ
* You can create read replicas of Multi-AZ source databases
* Read replicas can be promoted to be their own databases. This breaks the replication 
* You can have a read replica in a second region 

### DynamoDB
Amazon DynamoDB is a fast and flexible NoSQL database service for all applications that need consistent, single-digit millisecond latency at any scale. It is a fully managed database and supports both document and key-value data models. Its flexible data model and reliable performance make it a great fit for mobile, web, gaming,ad-tech, IoT, and many other applications.
* Stored on SSD storage
* Spread across 3 geographically distinct data centers
* Two types of reads
  * Eventual Consistent Read (default) - Consistency across all copies of data is usually reached within a second. Repeating a read after a short time should return the updated data (Best read performance). This is enabled by default. 
  * Strongly Consistent Reads - A strongly consistent read return a result that reflects all writes that received a successful response prior to the read

### Database Migration Service (DMS)
* DMS allows you to migrate databases from one source to another target
* You can use AWS DMS to migrate your data into the AWS cloud, between on-premise instance (through an AWS cloud setup), or between combinations of cloud and on-premises setup 
* You can do homogeneous migrations (same database engine) or heterogeneous migrations
* If you do a heterogeneous migration, you will need the AWS Schema Conversion Tool (SCT)

### Caching Services
Caching is a balancing act between up-to-date, accurate information and latency. We can use the following services to cache on AWS:
* CloudFront
* API Gateway
* ElastiCache - Memcached and Redis
* DynamoDB Accelerator (DAX)

### Elastic Map Reduce (EMR)
* EMR is used for big data processing
* Consists of a master node, a core node, and (optionally) a task node 
* By default, log data is stored in the master node
* You can configure replication to S3 on 5-minute intervals for all log data from the master node. This can help to recover in case of master node termination. However, this can only be configured when creating the cluster for the first time. 
