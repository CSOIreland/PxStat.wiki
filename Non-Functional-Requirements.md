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

### Availability
The system is already designed to run in a **Virtual Environment** to minimize any Availability issues.
Even better, both **Client tier**, **Server tier** and **Cache tier** can be distributed across several machines (either Virtual or Physical) and  attached to a **Load Balancer** in order to guarantee full Availability.
Full Availability can be achieved for the DB tier by running the **SQL Server** in **Fail Over** configuration.