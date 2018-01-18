Welcome to the Granular Computing Working Group wiki!

# Goals for the Granular Computing Platform

* Low latency: need to support the small tasks that only take 10-100us to complete.
* Large scale: we imaging applications composed of thousands of granules running concurrently.
* Highly Dynamic and Flexible:
    * Support applications that are bursty and unpredictable with rapid scale up/down and need to handle unpredictable events.
    * Support applications where control flow is dynamic where the structure of the execution depends on the input into the system.
* Performance Efficiency: low system overhead ( < 10% ); most of the cycles spent running an application should be running application code.
* Efficient resource utilization: when possible we would like to avoid "wasting" resources to achieve our goals.
* High Availability: support applications that need to be tolerant of machine or possibly datacenter failures.
* QoS/SLA Guarantees: consider ways of defining and providing performance guarantees.
* Low cost: consider applications that can take advantage of the more granular pricing structure.
* Security: consider applications that require protection and isolation between applications.
