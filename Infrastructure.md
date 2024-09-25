[Home](Home) / [Requirements](Requirements) / [Infrastructure](Infrastructure)


# Infrastructure

The nature of the Tiers can be based on either `physical `or `virtual ` Servers. They can also work in single-mode or as part of a [Cluster](https://en.wikipedia.org/wiki/Computer_cluster) or attached to a [Load-Balancer](https://en.wikipedia.org/wiki/Load_balancing_(computing)) for redundancy and performance:

* Single Server.
* Cluster of Servers.
* Servers attached to a Load-Balancer.

![image](https://user-images.githubusercontent.com/5030226/60878747-3f935800-a238-11e9-96c0-34e592a8391c.png)

# Configuration

It is possible to configure the infrastructure to optimize performance, redundancy and cost according to requirements and budget: from the most simple Option (E) where all tiers are hosted on the same infrastructure component, to the most complex **Option (A)** where each tier has a dedicated infrastructure component. 

The **Option (B)** is probably the best solution performance-wise when a load-balancer is not used and where the Server and Cache tiers are sharing the same infrastructure to reduce the internal network traffic and speed up the the response time of the API calls.

![image](https://user-images.githubusercontent.com/5030226/60878819-681b5200-a238-11e9-9d18-e08baa2baa48.png)

# Cloud Infrastructure

PxStat may be deployed in a Cloud infrastructure. This may be based on anty of the configurations shown above.
* #### [Creating an AWS Infrastructure](Creating-an-AWS-Infrastructure) 