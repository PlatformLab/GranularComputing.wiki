# Debugging

## Goals of Discussion
 - Agree on a definition of debugging for granular computing.
 - Agree on the goals of debugging.
 - Agree on what an easy-to-debug system would look like
 - Examine a few (strawman) designs and the implications /
   constraints they place on a design for granular computing platform

## Bugs we will defer to traditional debugging techniques
 - Bugs that can be reproduced entirely within a single granule
 - However, isolating the granule and environment that cause a single granule
   to fail is within scope for this discussion.

## Classes of bugs we are interested in making easier to debug
 - Granule crash
 - Shared storage corruption / distributed race conditions
 - Incorrect output
 - Distributed deadlock
 - Performance issues // Not covered in today's discussion

## What is the act of debugging?
 - Reproducing bugs
 - Getting visibility: What is the current state of the world?
 - Diagnosing root cause: What series of events caused the current state?
 - Detecting new bugs

## What unique challenges does debugging in a distributed setting present?
 - Global visibility:
     - Hard to order events happening across multiple processes.
     - Hard to trace data flow across multiple processes.
 - Reproducibility: 
     - Hard to reproduce bugs that only occur when timings of different processes align.
     - Example: Breakpoints in one process cause timeouts to occur in other processes

## What unique challenges does debugging in a granular setting present?
 - Short-lived granules ==> granules relevant to root cause of bugs have likely already exited; their run-time state may no longer available.
 - Bursty workloads ==> bugs that only occur under high parallelism
 - Increase in degree of distribution compared to normal distributed systems.

## What would an ideal system look like for debugging?
 - Whole-System Time Travel: Start with an undesirable system state (including
   exit with incorrect output, or hanging, or crash), and run the execution
   backwards until we see the root cause.
   - Currently believed to be infeasible
 - "Global" Visibility: Hierarchical view of past granule invocations and outputs
 - Diagnosing root cause: Run a specified subset of granules with inputs from the previous execution.
 - John: Do we ever need to delete data in such a system?

# Straw Man Designs

## D1: Data flow visualization
 - Applications tag all data with vector clocks; all data carries lineage  
   `+` Can trace set of granules that touched / influenced a piece of data  
   `-` Carrying lineage may be expensive

## D2: Automated control flow tracking at granule level
 - On granule invocations, log target granule and invocation arguments  
`+` No extra developer effort  
`-` Only execution history, no data history

## D3: High speed distributed breakpoint
 - Run a daemon on every machine in the cluster
 - Every "debuggable" granule will register a shared memory page with the daemon before beginning execution
 - Before externalizing any output, the granule will check the shared memory page to see if it should pause execution and connect to the debug daemon
 - Whenever a distributed breakpoint occurs, all the debug daemons across the cluster are contacted

## D3_V2: High speed distributed breakpoint
 - Run a daemon on every machine in the cluster
   - When a distributed breakpoint occurs, we will use signals or build some other mechanism to stop all granule executions as quickly as possible.

# Comments on Designs
 - John mentioned that we need a high-speed logging system, and Henry stated that this is necessary in any case for D1 and D2.
 - A problem with both versions of D3 is that there is a necessary delay between breakpoint triggering and breakpoint taking effect cluster-wide; this delay may be a substantial fraction of a granule's execution time, making D3 infeasible to actually use.
 - An additional problem with D3 is that the output of `info granule` will likely be larger than a user can actually analyze by hand.
 - Matei and John both mentioned that even with D1 and D2, the backward fanout problem can be a problem depending on the application.
