# Tiers

The system is based on a **4 Tiers** architecture:
1. Client
2. Server
3. Cache
4. DB

[[/images/Architecture/Tier01.png]]

### Client
The Client tier provides the user's interface based on the **Bootstrap 4** and **JQuery 3** frameworks (`HTML5`/`Javascript`/`CSS`).

### Server
The Server tier powers the Web-Services (API) through the `public `(anonymous) and `private `(authenticated) interfaces.
The  server-side language used is **C#** (.NET 4.7.2)

_If you look for running C# on Linux, then you can check out the [Mono-Project](https://www.mono-project.com)_

### Cache
The Cache tier enable the server-side caching, to speed up Web-Service requests and lower the workload on the DB.
The technology behind is **MemCacheD**, available for both Linux and Windows.

### DB
The Database tier is based on **SQL Server 2016** (Standard Edition) or higher.
This version (or higher) come shipped with the [Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine?view=sql-server-2016) feature to enable _Confidential Computing_.

_If you look for running SQL Server on Linux, then you can check out the [Installation guidance for SQL Server on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup?view=sql-server-2017)_

# Infrastructure

The nature of the Tiers can be based on either `physical `or `virtual ` Servers. They can also work in single-mode or as part of a Cluster/Load-Balancer for redundancy or scale-up performance:

* Single Server
* Cluster of Servers
* Servers attached to a Load-Balancer

[[/images/Architecture/Tier02.png]]

# Configuration

It is possible to configure the infrastructure to optimize performance, redundancy and cost based on requirements and budget: from the most simple Option (E) where all Software-Tiers are hosted on the same Hardware-Tier, to the most complex Option (A) where each Software-Tier has a dedicated Hardware-Tier. 

The **Option (B)** probably offers a good compromise in terms of _value for money_ or performance, where the Server and Cache Tiers are sharing the same infrastructure to reduce the internal network traffic and speed-up the response time.

Feel free to ask if you need advice to identify the best option for your architecture.