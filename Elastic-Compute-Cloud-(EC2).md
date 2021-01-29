# EC2
Elastic Compute Cloud (EC2) is a web service that provided resizable compute capacity in the cloud. Amazon EC2 reduces the time required to obtain and boot new server instances to minutes, allowing you to quickly scale capacity, both up and down, as your computing requirements change.
* **On-Demand** - Allows you to pay a fixed rate by the hour(or by the second) with no commitment 
* **Reserved** - Provides you with a capacity reservation, and offers a significant discount on the hourly charge for an instance. Contract terms are 1 year or 3-year terms
* **Spot** - Enables you to bid whatever price you want for instance capacity, providing for even greater savings if your applications have flexible start and end times.
* **Dedicated hosts** - Physical EC3 server dedicated for your use. Dedicated hosts can help you reduce costs by allowing you to use your existing server-bound software licenses 

# EC2 Tips
* Termination protection is turned off by default, you must turn it on
* On an EBS backed instance, the default action is for the root EBS to be deleted when the instance is terminated 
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