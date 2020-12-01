A CDN (Content Delivery Network) is a system of distributed servers that deliver webpages and other web content to a user based on the geographic locations of the user, the origin of the webpage, and a content delivery server.

* **Edge Location** - This is the location where content will be cached. This is separate from an AWS Region/AZ. Edge locations are not just READ only, you can write them too (that means to put an object on to them). Objects are cached for the life of TTL (Time to Live). You can clear/invalidate cached objects, but you will be charged
* **Origin** - This is the origin of all files that the CDN will distribute. This can be either an S3 bucket, an EC2 instance, an Elastic Loan Balancer, or Route53
* **Distribution** - This is the name (URL) given to the CDN which consists of a collection of Edge locations
* **Web Distribution** - Typically used for Websites
* **RTMP** - Used for Media Streaming 

**CloudFront/S3 Signed URLs and Cookies**
* Use Signed URLs/Cookies when you want to secure content so that only the people you authorize are able to access it
* A signed URL is for individual files. one URL = One File
* A signed Cookie is for multiple files. one Cookie = Multiple File
* If the origin is EC2 then use CloudFront URL/Cookie
* If the origin is S3 then use S3 URL/Cookie 