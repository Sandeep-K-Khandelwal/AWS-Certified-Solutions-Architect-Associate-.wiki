### Amazon Relational databases (RDS) - OLTP
* Microsoft SQL Server
* Oracle
* MySQL Server
* PostgreSQL
* Amazon Aurora
* MariaDB

### Amazon NoSQL Database
* DynamoDB

### Amazon Datawarehouse solution (OLAP) - It is used for Business Intelligence or Data Warehousing
* Redshift

### Amazon Caching Solution - Elasticache. It is used to speed up the performance of existing databases (frequent identical queries)
* Memcached
* Redis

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
Multi-AZ allows you to have an exact copy of your production database in another Availability Zone. AWS handles the replication for you, so when your production database is written to, this write will automatically be synchronized to the stand-by database. <br>
In the event of planned database maintenance, DB instance failure, or an availability zone failure, Amazon RDS will automatically failover to the standby so that the database operations can resume quickly without administrative intervention. No DNS endpoint change is required<br>
Multi-AZ is for disaster recovery only. It is not primarily used for improving performance. For performance improvement, you need read replicas. It is available for the following databases-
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
