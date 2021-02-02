# EC2
Elastic Compute Cloud (EC2) is a web service that provided resizable compute capacity in the cloud. Amazon EC2 reduces the time required to obtain and boot new server instances to minutes, allowing you to quickly scale capacity, both up and down, as your computing requirements change.
* **On-Demand** - Allows you to pay a fixed rate by the hour(or by the second) with no commitment 
* **Reserved** - Provides you with a capacity reservation, and offers a significant discount on the hourly charge for an instance. Contract terms are 1 year or 3-year terms
* **Spot** - Enables you to bid whatever price you want for instance capacity, providing for even greater savings if your applications have flexible start and end times.
* **Dedicated hosts** - Physical EC3 server dedicated for your use. Dedicated hosts can help you reduce costs by allowing you to use your existing server-bound software licenses 

# EC2 Tips
* Termination protection is turned off by default, you must turn it on
* On an EBS backed instance, the default action is for the root EBS to be deleted when the instance is terminated and additional EBS attached to the instance doesn't delete by default. However, these default settings can be changed.
* EBS root volume of your AMI can be encrypted. You can also use a third-party tool (such as bit locker etc) to encrypt the root volume, or this can be done while creating the AMIs in the console or using the API
* Aditional volumes can be encrypted 

# Security Group
* All Inbound traffic is blocked by default. You need to add inbound rules explicitly to allow inbound traffic 
* All Outbound traffic is allowed by default. You need to remove the default rule to restrict the traffic to the outside world
* Changes to Security groups take effect immediately
* You can have any number of EC2 instances within a security group
* You can have multiple security groups attached to EC2 instances
* Security Groups are **STATEFUL**. If you create an inbound rule allowing traffic in, that traffic is automatically back out again
* You cannot block specific IPS addresses using Security Groups, instead use Network Access Control Lists
* You can specify allow rules, but not deny rules

# EBS
Amazon Elastic Block Store (EBS) provides persistent block storage volumes for use with Amazon EC2 instances in the AWS Cloud. Each Amazon EBS volume is automatically replicated within its availability zone to protect you from component failure, offering high availability and durability

* 5 Different types of EBS storage -
  * General Purpose SSD - General purpose SSD volume that balances price and performance for a wide variety of transaction workloads
  * Provisioned IOPS SSD - Highest-performance SSD volume designed for mission-critical applications
  * Throughput Optimized HDD - Low-cost HDD volume designed for frequently accessed, throughput intensive workloads
  * Cold HDD - Lowest cost HDD volume designed for less frequently accessed workloads
  * EBS Magnetic - Previous generation HDD

| Volume Types      | General Purpose SSD | Provisioned IOPS SSD | Throughput Optimized HDD | Cold HDD    | EBS Magnetic | 
|-------------------|---------------------|----------------------|--------------------------|-------------|--------------|
| Use Cases         | Most work Loads     | Databases            | Big Data & DataWarehouse |File Servers | Workloads where data is infrequently accessed|
| API Name          | gp2                 | io1                  | st1                      | sc1         | Standard     |
| Max. IOPS/ Volume | 16,000              | 64,000               | 500                      | 250         | 40-200       |

* EBS Facts
  * Volume exists on EBS. Think of EBS as a virtual hard disk
  * Snapshots exist on S3. Think of snapshots as a photograph of the disk
  * Snapshots are a point in time copies of Volumes
  * Snapshots are incremental - This means that only the blocks that have changed since your last snapshots are moved to S3
  * If this is your first snapshot, it may take some time to create
  * To create a snapshot for Amazon EBS volumes that serve as root devices, you should stop the instance before taking the snapshots as a best practice. However, you can take a snapshot while the instance is running 
  * You can create AMI's from snapshots
  * You can change EBS volume sizes on the fly, including changing the size and storage type
  * Volumes will always be in the same availability zone as the EC2 instance
  * To move an EC2 volume from one AZ to another, take a snapshot of it, create an AMI from the snapshot and then use the AMI to launch the EC2 instance in a new AZ
  * To move an EC2 volume from one region to another, take a snapshot of it, create an AMI from the snapshot and then copy the AMI from one region to another region. The use the copied AMI to launch the new EC2 instance in the new region

# EBS Vs Instance store Volumes
* Instance Store Volumes are sometimes called Ephemeral Storage
* Instance store volumes cannot be stopped. If the underlying host fails, you will lose your data
* EBS backed instances can be stopped. You will not lose the data on this instance if it is stopped 
* You can reboot both, you will not lose your data
* By default, both ROOT volumes will be deleted on termination. However, with EBS volumes, you can tell AWS to keep the root device volume

# ENI vs ENA vs EFA
* **ENI** - For basic networking. Perhaps you need a separate management network to your application network or a separate logging network and you need to do this at low cost, in this scenario use multiple ENIs for each network 
* **ENA (Enhanced Network)** - For when you need speeds between 10GBPS and 100GBPS. Anywhere you need reliable, high throughput.
* **EFA (Elastic Fabric Adaptor)** - For when you need to accelerate High-Performance Computing (HPC) and machine learning applications or if you need to do an OS by-pass. If you see a scenario question mentioning HPC or ML and asking what network you want, choose EFA.

# EBS volume encryption
* Snapshots of encrypted volumes are encrypted automatically
* Volumes restored from encrypted snapshots are encrypted automatically 
* You can share snapshots, but only if they are unencrypted 
* These snapshots can be shared with other AWS accounts or made public but they have to be unencrypted 
* You can now encrypt root device volumes upon creation of the EC2 instance 
* In case you didn't encrypt the root device volume at the time of EC2 creation, you can encrypt using the below process
  * Create a snapshot of the unencrypted root device volume 
  * Create a copy of the snapshot and select the encrypt option
  * Create an AMI from the encrypted snapshot
  * Use that AMI to launch new encrypted instances 

# Spot instances
* Amazon EC2 Spot instances let you take advantage of unused EC2 capacity in the AWS Cloud. Spot Instances are available at up to 90% discount compared to On-Demand prices. You can use Spot Instances for various stateless, fault-tolerant, or flexible applications, such a big data, containerized workloads, CI/CD web servers, high-performance computing (HPC), and other test and development workloads. 
* To use Spot Instances, you must first decide on your maximum Spot price. The instance will be provisioned so long as the Spot price is BELOW your maximum Spot price. The hourly Spot price varies depending on capacity and region. If the Spot price goes above your maximum, you have two minutes to stop or terminate your instance. 
* You may also use a Spot block to stop your Spot Instances from being terminated even if the Spot price goes over your max Spot price. You can set Spot blocks for between one to size hours currently. 
* Spot instances are not good for Persistent workload, Critical jobs, Databases
* **Spot Fleets** - A Spot Fleet is a collection of Spot Instances and, optionally On-Demand instances. The Spot Fleet attempts to launch the number of Spot Instances and On-Demand Instances to meet the target capacity you specified if the Spot Fleet request. The request for Spot Instances is fulfilled if there is the available capacity and the maximum price you specified in the request exceeds the current Spot Price. The Spot Fleet also attempts to maintain its target capacity fleet if your Spot instances are interrupted. 

# EC2 Hibernate
When you hibernate an EC2 instance, the operating system is told to perform hibernation (suspend-to-disk). Hibernation saves the contents from the instance memory (RAM) to your Amazon EBS root volume. We persist the instance's Amazon EBS root volume and any attached Amazon EBS data volumes. 

When we start the instance out of the hibernation:
* The Amazon EBS root volume is restored to its previous state 
* the RAM contents are reloaded
* The processed that were previously running on the instance is resumed
* Previously attached data volumes are reattached and the instance retains its Instance ID

**Hibernate facts**
* With EC2 Hibernate, the instance boots much faster. The operating system does not need to reboot because the in-memory state (RAM) is preserved. 
* The instance hibernate is useful for long-running processes and services that take time to initialize 
* EC2 hibernate preserves the in-memory RAM on persistent storage (EBS)
* Much faster to boot up because you do not need to reload the operating system
* Instance RAM must be less than 150 GB
* Instance families include C3, C4, C5, M3, M4, M5, R3, R4, and R5
* Available for Windows, Amazon Linux 2 AMI, and Ubuntu 
* Instance can't be hibernated for more than 60 days
* Available for On-Demand instances and Reserved instances 
* Root volume should be encrypted 

# CloudWatch
* Amazon CloudWatch is a monitoring service to monitor your AWS resources, as well as the applications that you run on AWS
* CloudWatch monitors the performance 
* CludWatch with EC2 will monitor events every 5 minutes by default. You can have 1-minute detail monitoring by turning on details monitoring 
* We can create AloudWatch alarms that trigger notifications 
* CloudWatch can monitor things like
  * Compute - EC2 instances, Autoscaling Groups, Elastic Load Balancers, Route53 Health Checks
  * Storage & Content Delivery - EBS Volumes, Storage Gateways, CloudFront
* CloudWatch can monitor Host level metrics such as:
  * CPU
  * Network
  * Disk
  * Status Check
* What can I do with CloudWatch
  * Dashboards - Creates an awesome dashboard to see what is happening with your AWS environment 
  * Alarms - This allows you to set alarms that notify you when particular thresholds are hit
  * Events - CloudWatch Events helps you to respond to state changes in your AWS resources
  * Logs - Cloudatch logs helps you to aggregate, monitor, and store logs 
# CloudTrail
AWS CloudTrail increases visibility into your user and resource activity by recording AWS Management Console actions and API calls. You can identify which users and accounts called AWS, the resource IP address from which the calls were made, and when the calls occurred. 

# AWS Command Line
* You can interact with AWS from anywhere in the world by just using the command line (CLI)
* You will need to set up access in IAM by creating an access key and secret access
* With the above setup, the access key and secret access will be stored as plain text at the client end and that could be a security issue
* To avoid the security issue, we could create and attach a role to the AWS services
* Roles are more secure than storing your access key and secret access key on individual instances 
* Roles are easier to manage
* Roles can be assigned to an EC2 instance after it is created using both the console & command line
* Roles are universal - You can use them in any region


