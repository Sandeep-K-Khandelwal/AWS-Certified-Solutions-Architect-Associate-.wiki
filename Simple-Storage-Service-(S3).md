# What is S3
* S3 is **object-based** i.e. it allows you to upload files
* Files can be from 0 bytes to 5 TB
* There is unlimited storage
* Files are stored in Buckets 
* **S3 is a universal namespace**. that is, names must be unique globally
* Not suitable to install an operating system on
* Successful uploads will generate a 200 HTTP status code
* You can turn on **MFA delete**

# The key fundamentals of S3 are
* Key (This is simply the name of the object)
* value (This is simply the data and is made up of aa sequence of bytes)
* Version ID (Important for versioning) 
* Metadata (Data about the data you are storing)
* Subseresources
  * Access Control lists
  * Torrent 

# Read and Write consistency for S3
* Read after Write consistency for PUTS of new objects
* Eventual consistency for overwrite PUTS and DELETES (can take some time to propagate)

# S3 storage classes
* S3 standard - Stored redundantly across multiple devices in multiple availability zones, and designated to sustain the loss of 2 availability zones concurrently 
* S3 IA (Infrequently accessed) - For data that is accessed less frequently, but requires rapid access when needed. Lower fee than S3, but you are charged a retrieval fee 
* S3 One Zone - IA - For where you want a lower-cost option for infrequently accessed data, but do not require multiple availability zone data resilience 
* S3 Intelligent tiering - Designed to optimize costs by automatically moving data to the most effective access tier, without performance impact or operational overhead 
* S3 Glacier - S3 Glacier is a secure, durable, and low-cost storage class for data archiving. Retrieval times configurable from minutes to hours. 
* S3 Glacier Deep Archive - S3 Glacier Deep Archive is Amazon S3's lowest cost storage class where the retrieval time of 12 hours is acceptable 
