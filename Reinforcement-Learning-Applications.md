# Reinforcement Learning (RL): A Potential Application of Granular Computing?

Here we explore the possibility of supporting RL applications in our granular computing platform.

## Typical Structure of RL Applications
### Key Concepts
* Agent
* Environment
* Action
* Policy
* State
* Reward

![](https://upload.wikimedia.org/wikipedia/commons/1/1b/Reinforcement_learning_diagram.svg)

### Pseudocode
```python
# The pseudocode here is adapted from Figure 2 of the Ray paper.

# Perform simulation under a given policy, return actions taken at each
# time step along with the resulting states and the rewards received.
def rollout(policy, environment):
    trajectory = []
    state = environment.init_state()
    while (not environment.is_final_state(state)):
        # Compute the next action using the policy and use that action to
        # advance the simulation state.
        action = policy.compute_next_action(state)
        state, reward = environment.step(state, action)
        trajectory.append(action, state, reward)
    return trajectory

# Learn a policy in a given simulated environment.
def train_policy(environment):
    # Start with a random policy.
    policy = random_policy()

    # Each iteration of the following loop is one training step.
    for step in range(MAX_TRAINING_STEPS):
        sim_results = []

        # Perform a large number of simulations and use the results
        # to update the policy.
        for i in range(MAX_SIMULATIONS):
            sim_results.append(rollout(policy, environment))
        policy.update(sim_results)
    return policy
```

### A Brief Walkthrough of the Pong Example?
TODO

## Why We Care?
* Low-latency: end-to-end latency of the control loop < single-digit milliseconds
* High task throughput: millions of micro-simulations per second?
* Bursty?
* Highly flexible programming model
    * Dynamic task creation: new tasks can be launched based on the results or the durations of other tasks; or, the underlying computation graph is dynamic
    * Arbitrary task dependency: the computation graph is a general DAG
    * Asynchrony: e.g. the duration of different simulations vary a lot depending on the actions taken, update the policy as soon as a simulation finishes
    * Stateful computation: tasks may operate on stateful objects (e.g. simulator, neural network weights) 
* Anything else?

## Study Case: Ray framework from RiseLab
Ray is a distributed execution framework for RL applications. At the very high-level, Ray appears like a DSL embedded in python and Ray programs can be read pretty much as single-threaded vanilla python programs.

### Key Concepts
Ray attempts to parallelize single-threaded python programs by introducing two new concepts:
* Remote Function (RF): side-effect free python functions made remotely executable
    * Asynchronous invocation: invoking an RF returns a future immediately
    * Arbitrary data dependency: futures returned by one RF can be passed to another RF as inputs to encode task dependencies
    * Nested invocation: an RF can invoke other RFs
* Actor (or Remote Class): stateful python object whose (non-pure) methods can be invoked remotely
    * Serial execution: all methods invocations are serialized by the actor

### Ray API
Ray's API is rather simplistic:
* `futures = f.remote(args)`: remote function invocation
* `actor = Class.remote(args)`: actor instantiation
* `futures = actor.method.remote(args)`: actor method invocation
* `objects = ray.get(futures)`: block until all `futures` are available
* `futures_done = ray.wait(futures, k, timeout)`: block until at least `k` futures become available
* `obj_id = ray.put(object)`: optimization only? 

### Examples Made Simple
The Ray paper gives three abstracted examples to illustrate how easy it is to program in Ray:
* Evolution Strategies
* Tree Reduce
* Hyperparameter Search

## Discussion
* Where do other existing frameworks (Spark?) fall short in supporting RL applications?
* What restriction does the Ray framework put on the programs?