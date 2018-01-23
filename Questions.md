# Questions

This page contains a running list of questions about Granular Computing that the Granular Computing Working Group has generated.

* QoS/SLA: how to provide guarantees?
* State: How to use? How to store?
* Hardware Accelerators (GPUs, ASICs, FPGAs, TPUs, etc.): How does it fit in?
* Overhead: How to minimize? Balance task duration and overhead?
* What do applications look like?
* Security? Isolation?
* Performance Isolation? Multi-tenancy
* Handle bursty workloads?
* Level of durability?
* How to invoke granules?
* How can we make debugging easy?
* How do we develop/deploy/evolve applications?
* Should we target specific hardware? Or be agnostic? (e.g. Intel vs ARM)
* Right language for programing applications?
* Right language for programing the Granular Computing platform?
* Programing Model: What's the API granule developers use?
* Relationship between granules: What does granule to granule communication look like?
* Do we need to give up on performance of long tasks?
* Does the platform have specific hardware requirements?
* Scheduling and Placement:
    * Who is invoking the granules? Granules make granules? Centralized granule launcher?
    * Do we invoke 1 or many granules at a time?
    * Do we have space for all code to live in memory?
    * What are the goals for scheduling?
    * What is the cost of scheduling?
* How do we break applications into granules?
* How big is an application?
* How does Non-volatile Memory fit into the platform?
* Cold start: Is cold start common for applications?  How would we make it fast?
* How can we upgrade long running services?
* Should we design a general purpose platform or target specific applications?
* Do 1970's OS APIs still make sense for granular computing? (e.g. Processes, Virtual Memory, Paging, etc)
* Can we take advantage of ARM CPUs?  (e.g. different memory model)
* Name?  What should we name our platform?
* To what degree does a granule know what resources it needs before execution?