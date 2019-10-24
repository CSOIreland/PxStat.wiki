[Home](Home) / [Requirements](Requirements) / [Hardware-Requirements](Hardware-Requirements)

The hardware requirements vary for each Tier, depending on the expected workload and OS (Operating System). 
The recommendations are based on the following requirements:

<details>
<summary>Minimum Requirements</summary>

  * Hosting only small data-sets, up to few hundred thousand data cells each. (Please note the number of data-sets is almost irrelevant)
  * Having less than one hundred `Administrators`/`Power Users`/`Moderators` managing the system
  * Expecting a low/moderate Web traffic coming from both Users and M2M (_Machine To Machine_) queries
</details>

<details>
<summary>Standard Requirements</summary>

* Hosting data-sets of any size, up to few million data cells each. (Please note the number of data-sets is almost irrelevant)
* Having hundreds of `Administrators`/`Power Users`/`Moderators` managing the system
* Expecting a moderate/intense Web traffic coming from both Users and M2M (_Machine To Machine_) queries
</details>

<details>
<summary>Custom Requirements</summary>

Please raise a new [Issue](https://github.com/CSOIreland/PxStat/issues/new/choose) as **General Query** in GitHub to inquiry about your custom requirements, based on:
* Size and number of your data-sets
* Number of `Administrators`/`Power Users`/`Moderators` managing the system
* Expected Web traffic, preferably broken down by Users and M2M (_Machine To Machine_)
</details>

### Physical Vs Virtual Machines
PxStat can run on both Physical Machines (**PMs**) and Virtual Machines (**VMs**). 
Each solution has its own Pros & Cons, please find below some general information:

<details>
<summary>Management</summary>

* VMs are usually easier to maintain than PMs. 
* VMs can recover from server failure in matter of few clicks, while PMs may require a long time or even days. 
* PMs must be closely inspected for any deficiency and any additional hardware should be installed and set up before it can be used. On the contrary, VMs are built upon physical hardware which is ready for use, thus VMs can be created, extended and powered up in a few minutes' time.
* VMs requires a broader level of expertise and specific skills compared to PMs. VMs requires an additional management layer on top the (traditional) physical one.
</details>

<details>
<summary>Portability</summary>

* One of the major advantage of using VMs is portability. VMs can be easily and quickly moved across the virtual environment and even from one infrastructure to another. On the contrary, moving PMs requires more resource-intensive tasks and more time.
</details>

<details>
<summary>Scalability</summary>

* VMs provide the option of on-demand scalability, which allows to expand (or shrink) resources easily and in a very short time. On the contrary, PMs require a longer process of installation and configuration of resources.
</details>

<details>
<summary>Capacity</summary>

* PMs do not use their resources always to maximum levels, with an average production capacity being estimated at only 25%: thus, a lot of computing resources are left unused, which is not cost-effective. On the other hand, VMs can achieve an optimum capacity, taking care and distributing underutilized resources among other VMs which need them most.
</details>

<details>
<summary>System & Disaster Recovery (DR)</summary>

* VMs are designed to quickly restore mission-critical data and operations to reduce system downtime and minimize its negative impact on business. Instead, PMs require a longer system downtime to restore business operations.
* The DR process in VMs is much simpler. VMs can be easily restored entirely at a DR site, resulting in almost zero downtime. To ensure that the DR process runs smoothly, consider procuring a reliable DR solution.
</details>

<details>
<summary>Security</summary>

* Security management is more easily configurable in VMs than PMs. Protection for PMs is built for each individual server, depending on computing capabilities, resources and sensitivity of data.
* VMs can be protected on the basis of a universal security model. Security policies and procedures can be developed, documented and implemented from a single point rather than individually applied to all PMs.
</details>

<details>
<summary>Cost</summary>

* Building and maintaining PMs can be quite expensive. This is due to constant hardware and software upgrades, frequent system failures, and breakdown of computer components and equipment, which are difficult or even impossible to repair.
* VMs are considered a suitable option to distribute resources and optimize costs. However, consider that VMs may require software licenses.
</details>

<details>
<summary>Performance</summary>

* Generally speaking PMs are usually more powerful than VMs, but also more inefficient.
* Performance can be easily tuned in VMs, achieving optimum results based on the business needs, while PMs are hard to enhance.
</details>

### Client tier
The Client tier is based on Web technologies (HTML5, JS, CSS etc...) and the hardware requirements are generally low because it serves only static content. 
Both p
 run on any Operating System and Web Server. The present documentation is based on a Microsoft environment:

* **Windows Server 2012 R2 Standard** (or higher)
* **IIS 8.5 - Internet Information Services** (or higher)

**N.B.** It is recommended to have an **SSL Certificate** for the system to run over **HTTPS**.
 
### Server tier

The Server tier requires a .NET Framework which is Microsoft native.
The good news is that the .NET Framework is available on Linux too, please check out the [Mono-Project](https://www.mono-project.com).
The present documentation is based on a Microsoft environment:

* **Windows Server 2012 R2 Standard** (or higher)
* **IIS 8.5 - Internet Information Services** (or higher)
* **.NET Framework 4.7.2 Runtime**

**N.B.** It is recommended to have an **SSL Certificate** for the system to run over **HTTPS**.

### Cache tier (optional)

The Cache tier is based on the popular [MemCacheD](https://memcached.org) solution. 
This is a free & open source, high-performance, distributed memory object caching system.

The latest stable version for Unix environments can be found on the Official MemCacheD website.
The present documentation is based on a Microsoft environment and you can find the latest Windows binaries at https://github.com/nono303/memcached

The present documentation is based on:
* **MemCacheD 1.5.15** (or higher)
* **NSSM 2.24** (Non-Sucking Service Manager) (or higher) 

**N.B.** The NSSM is recommended in order to run MemCacheD as a Service

### DB tier 

The Database tier is based on the **SQL server** solution and the present documentation is based on a Microsoft environment:
* **SQL Server 2016 (Standard Edition)** (or higher) 
* **SQL Server Management Studio v.17.4** (or higher).

**N.B.** The version **2016 (Standard Edition)** (or higher) is required in order to avail of the **Always Encrypted** feature.

If you look for running SQL Server on Linux, then you can check out the [Installation guidance for SQL Server on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup?view=sql-server-2017)