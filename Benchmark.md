[Home](Home) / [Requirements](Requirements) / [Benchmark](Benchmark)

# WORK IN PROGRESS

The benchmark aims to provide an insight about the performance of the APIs (Web Services) operating across **Server Tier**, **DB Tier** and **Cache Tier** all jointly assessed. Please note the **Client Tier** is not covered by the present stress test because it depends on the client's device/hardware/software.

The performance has been tested by using the open-source application [RESTful Stress](https://github.com/maurobussini/restful-stress) and the results are are based on the following environment:

#### [Architecture Requirements](Architecture)
* Infrastructure in **Configuration (B)**

#### [Hardware Requirements](Hardware-Requirements)
* **Virtual** environment
* **Standard** requirements

### Normal Load Test
This stress-test simulate a kind of normal workload, with a hypothetical scenario of **100 Users** hitting continuously **every second** and fetching a selection of about **3.000 data-points** from a database containing about 200.000.000 data-points.

**RESTful Stress** configuration:
* `Iterations: 1000`
* `Delay: 10ms`
* `Warm-up: 10`
* `Timeout: 30s`

The following results highlight the benefit of implementing the Cache Tier, with results at least **3 times faster**. They also demonstrate the capacity of the web server to deal with a high number of user-requests.

The average response time is **86ms.** (0,09 seconds) with the **Cache Tier** `ENABLED`.

![image](https://user-images.githubusercontent.com/53212047/83521027-8801d700-a4d6-11ea-9f13-928d43d036d2.png)

The average response time is**283ms.** (0,28 seconds) with the **Cache Tier** `DISABLED`. 

![image](https://user-images.githubusercontent.com/53212047/83521103-a2d44b80-a4d6-11ea-9bc4-c5257fcdd751.png)


### Heavy Load Test
Considering the good capacity of the web server to deal with a high number of user-requests, this stress-test simulates a kind of heavy workload **increased of about 40 times** in the same hypothetical scenario of **100 Users** hitting continuously **every second** and fetching a selection of about **120.000 data-points** (40 times bigger) from a database containing about 200.000.000 data-points.

**RESTful Stress** configuration:
* `Iterations: 100`
* `Delay: 10ms`
* `Warm-up: 10`
* `Timeout: 30s`

The following results demonstrate the capacity of the application to deal with a heavy workload without impacting sensibly on performance.

The average response time is less than **291ms.** (0,29 seconds) with the **Cache Tier** `ENABLED`.

![image](https://user-images.githubusercontent.com/53212047/83520471-a5827100-a4d5-11ea-8c97-9ecc4d95025b.png)

The average response time was **3.077ms.** (3,08 seconds)with the **Cache Tier** `DISABLED`. 

![image](https://user-images.githubusercontent.com/53212047/83520253-4b81ab80-a4d5-11ea-894b-2957e004c8de.png)
