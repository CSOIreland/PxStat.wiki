# WORK IN PROGRESS


[Home](Home) / [Requirements](Requirements) / [Non Functional Requirements](Non-Functional-Requirements)

Here you can find information about the **Non Functional Requirements**.

Non Functional Requirements (NFR) cut across the software functionality, spanning across all the modules and features. These requirements go deep in to the **Architecture**.

### Scalability
Data Dissemination is an _on-demand business model_ where it's extremely difficult to predict the load on the system. 
PxStat is designed to work also on **Virtual Environments** (self or cloud hosted), taking  advantage of the on-demand resource consumption model, in order to scale up and down resources efficiently and quickly.

The system is also based on **Modular Components**. It is possible to enable/disable modules according to business needs as well as integrate new modules easily to future proof and extend the life-cycle of the system.

### Performance
PxStat keeps up with the constant increase of internet speed and variety of devices available by offering a full _responsive_ and _lightweight_ interface based on the popular [Bootstrap](https://en.wikipedia.org/wiki/Bootstrap_(front-end_framework)) framework.

Performance is consciously taken in to considerations and features like _asynchronous processing_, _delegation of services_ and _caching_ are all implemented to avoid or minimize potential bottlenecks.

The system is optimized for low-bandwidth connections and to run on any current mobile/desktop device.
Response time are also kept as low as possible, below the second for all requests with the exception of data-set downloads where performance is dictated by the size of the data-set.


The Cache tier plays also the important role to 
 ility there is a general tendency to expect speedy response from internet based applications. Software users are going to expect the same, regardless of the type of application or the volume of processing that happens behind the screens. Therefore, architects will have to  the potential performance bottlenecks and implement designs that can help leverage concepts like , micro services architecture, multi-data availability, etc.




This is where software architects will have to leverage the cloud model to

The core-system is based on a Four-Tier architecture:
1. **Client**
2. **Server**
3. **Cache**
4. **DB**

![image](https://user-images.githubusercontent.com/5030226/60878652-ffcc7080-a237-11e9-8ddc-e15f973b14b2.png)

### Client
The Client tier provides the user's interface based on the [Bootstrap 4](https://en.wikipedia.org/wiki/Bootstrap_(front-end_framework)) and [JQuery 3.x](https://en.wikipedia.org/wiki/JQuery) frameworks (`HTML5`/`Javascript`/`CSS`).

### Server
The Server tier powers the Web-Services (API) through `public `(anonymous) and `private `(authenticated) interfaces.
The coding language adopted is [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)) (aka C Sharp / .NET 4.7.2)

_If you look for running C# on Linux, then you can check out the [Mono-Project](https://www.mono-project.com)_

### Cache
The Cache tier enables the server-side caching, to speed up Web-Service requests against the Server tier, reduce the network traffic between the Server / DB tiers and scale down the workload on the DB tier.
The technology behind is [MemCacheD](https://en.wikipedia.org/wiki/Memcached), available for both Linux and Windows.

### DB
The Database tier is based on **SQL Server 2016** (Standard Edition) or higher.
This version (or higher) come shipped with the [Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine?view=sql-server-2016) feature to enable _Confidential Computing_.

_If you look for running SQL Server on Linux, then you can check out the [Installation guidance for SQL Server on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup?view=sql-server-2017)_

# Infrastructure

The nature of the Tiers can be based on either `physical `or `virtual ` Servers. They can also work in single-mode or as part of a [Cluster](https://en.wikipedia.org/wiki/Computer_cluster) or attached to a [Load-Balancer](https://en.wikipedia.org/wiki/Load_balancing_(computing)) for redundancy and performance:

* Single Server
* Cluster of Servers
* Servers attached to a Load-Balancer

![image](https://user-images.githubusercontent.com/5030226/60878747-3f935800-a238-11e9-96c0-34e592a8391c.png)

# Configuration

It is possible to configure the infrastructure to optimize performance, redundancy and cost according to requirements and budget: from the most simple Option (E) where all tiers are hosted on the same infrastructure component, to the most complex Option (A) where each tier has a dedicated infrastructure component. 

The **Option (B)** is probably the best solution performance-wise, where the Server and Cache tiers are sharing the same infrastructure to reduce the internal network traffic and speed up the the response time of the API calls.

![image](https://user-images.githubusercontent.com/5030226/60878819-681b5200-a238-11e9-9d18-e08baa2baa48.png)