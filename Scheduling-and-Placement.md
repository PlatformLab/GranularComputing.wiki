# Scheduling and Placement

## How do we pick a machine?
* Randomly?
* Round robin?
* Local?
* Power of two choices?

## Inconclusive thoughts:
* Resources packing: place granules on machines with the appropriate resources available.
* Load balancing? (Why?) 
* Warm start? Should all granules be pre-loaded and ready to run? 
* Pricing Model (which factors in 
* Support mixture of jobs
    * reactive, foreground, bursty
    * large batch (inside or outside platform)
* How can we tackle isolation setup/cold start overhead? 