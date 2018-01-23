# Fundamental Principles and Rules

Here we list the principles and rules that we believe can't circumvent or break.

## Decentralized Scheduler

As a goal, the Platform should be able to place and schedule an entire datacenter full of granules.  In the limit, we could be attempting to support thousands of granules per second per core, ten's of millions of granules per second within a single datacenter.  We don't believe that a single centralized schedule will be schedule ten's of millions of granules per second.  As such, a decentralized scheduler will be necessary.

## Bursty Workloads Precludes High Average Utilization

As a goal, the Platform should support low latency and bursty workloads.  To support bursty applications, the Platform needs the be provisioned with enough resources to run the applications at peak load; running applications with high average utilization would leave no headroom to support bursts.  As such, we can't both support low latency bursty applications and run them at high utilization.
