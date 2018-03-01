# Avoiding Cold Start
(2018-03-01)

## Goals of Discussion
 - Agree on a definition of cold start for granular computing platform.
 - Agree on the goals we want to achieve.
 - Discuss sources of cold start for granular computing platform.
 - Discuss a few designs and their advantages/disatvantages respectively.

## Definition of cold start
 - The definition of cold start for AWS Lambda (by [Yan Cui](https://hackernoon.com/im-afraid-you-re-thinking-about-aws-lambda-cold-starts-all-wrong-7d907f278a4f)):
   - A cold start occurs when an AWS Lambda function is invoked after not being used for an extended period of time resulting in increased invocation latency.
   - Cold start happens once for each concurrent invocation of the function, not just the first one.
 - Cold start is the phenomenon of extended startup time due to inactivity for a relatively long period of time, or after the update of the code.

## What is our expectations / goals of avoiding cold start?
 - We want to minimize the startup latency for granules, for both warm and cold start.
 - The startup should be fast enough, even when the granule is cold, to meet SLA/SLO.

## Classes/Sources of Cold Start
 - First submission of the code/ granule
 - Invocations after modifications
    - We want to support seamless update
    - For the first two types, we need develope a way to quickly distribute the code to all machines
 - Concurrent/bursty invocations after a long period of time
    - We will focus on discussing the solutions for this type today

## Why we need avoid cold start for granular computing platform?
 - Low latency: granules usually only execute 10~100us, so that the invocation time even at cold start should not exceed the execution time. For AWS Lambda, the startup latency is usually 100 ms, and up to 1 minute at cold start.
 - Granular computing platform's nature to support applications that are bursty and unpredictable with rapid scale up/down.

## Things to consider
 - Programming model: can we support arbitrary code? Different languages have different time to startup runtime, referring to this [post](http://theburningmonk.com/2017/06/aws-lambda-compare-coldstart-time-with-different-languages-memory-and-code-sizes/), Python runtime has lower startup time than Java on AWS lambda.
 - Isolation level between different granules: we need to consider isolation for both security and performance reasons. Each AWS lambda lives on its own container, so it would be slow to startup at cold start.
 - What limitations are acceptable? limit the granule's size, dependencies, execution time, permission of syscalls?

## Straw Man Designs
The designs are presented in the order of the highest -> lowest isolation level.

### D0: Each granule in an isolated container. Make it a user's responsibility to keep the granules warm.
 - This is what AWS Lambda is doing. We can keep each granule warm (in memory) for 20 minutes.
 - Based on the solution from the [blog](https://hackernoon.com/im-afraid-you-re-thinking-about-aws-lambda-cold-starts-all-wrong-7d907f278a4f) and [this one](https://medium.com/@lakshmanLD/resolving-cold-start%EF%B8%8F-in-aws-lambda-804512ca9b61), users can use fake load to invoke concurrent Lambdas every 20 minutes to keep it warm.  
  `+` Easiest way to implement, put the responsibility on user's side  
  `+` Little waste of resources (memory, CPU)  
  `+` Little limitations to users  
  `+` Provide highest level of isolation  
  `-` Slow to start: each granule lives in its own container (That's why AWS Lambda cold start is terrible)    
  `-` Add cognition overhead to users, and hard to work with (users need to plan fake workload themselves)

### D1: ~~Limit the granules to be static binaries~~
 - ~~Distribute static binaries to all machines, and warm-up (load in memory) all binaries periodically~~  
  `+` ~~No dependency issue~~  
  `+` ~~Easy to implement~~  
  `-` Limit the flexibility of granular computing platform    
  `-` We decide that this design is not realistic and not beneficial.

### D2: Invoke granules in a self-contained, sharable mini-container 
 - Start thousands of mini-containers in all machines, and warm-up (load in memory) all containers periodically. Multiple granules can share the same container, but only allow one granule to run at a time.  
  `+` Provide medium isolation level between different granules  
  `-` Still running on another level of virtualization, the performance may not be ideal.   

### D3: All granules run as processes in the same OS, share file system
 - All granules will run under the same environment, they can share libraries  
  `+` Quick start, don't need to initialize environment for each granule  
  `+` The same library only loaded once on one machine. Save resources    
  `-` Hard to isolate granules  

### D4: Use one giant process to manage all granules, each granule is a thread in the process
 - Share the memory space. The least level of isolation  
  `+` Can provide the fastest startup time. Highest performance.    
  `-` Security problem due to no isolation at all  

## Comments on Designs
 - John and Seo Jin mentioned that we may only be able to meet 3 out of 4 goals:
   - Perfect Isolation  
   - Fast startup  
   - Resource efficiency under multi-tenancy  
   - Flexibility of programming languages that users can choose
 - Collin suggested that we can use the share containers for the granules in the same application / tenant. We only isolate granules from different tenants with containers or other techniques. Currently, AWS Lambda would isolate Lambdas in different containers even they are from the same application.
