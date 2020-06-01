[Home](Home) / [Requirements](Requirements) / [Benchmark](Benchmark)

# WORK IN PROGRESS

The benchmark aims to provide an insight about the performance of the APIs (Web Services) operating across **Server Tier**, **DB Tier** and **Cache Tier** all jointly assessed. Please note the **Client Tier** is not covered by the present stress test because it depends on the client's device/hardware/software.

These results are are based on the following environment:

#### [Architecture Requirements](Architecture)
* Infrastructure in **Configuration (B)**

#### [Hardware Requirements](Hardware-Requirements)
* **Virtual** environment
* **Standard** requirements

## Benchmark Configuration
The performance has been tested by using the open-source application [RESTful Stress](https://github.com/maurobussini/restful-stress).

### Standard Load Test
This Standard stress-test targets an hipotetical scenario of 100 users hitting the API simultaneously and continuously
* **1000 Iterations**, hitting the API simultaneously and continuously:
  * `Iterations: 1000`
  * `Delay: 10ms`
  * `Warm-up: 10 Iterations`

The average response time was **86ms.** with the **Cache Tier** `ENABLED`.
![image](https://user-images.githubusercontent.com/53212047/83442798-acab6f80-a440-11ea-9c9e-88a2c6bbb047.png)

The average response time was **283ms.** with the **Cache Tier** `DISABLED`.
![image](https://user-images.githubusercontent.com/53212047/83443470-b4b7df00-a441-11ea-834e-1b864f0721cb.png)