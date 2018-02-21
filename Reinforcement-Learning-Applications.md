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
* Low-latency: end-to-end latency of the control loop < 10 ms
* High task throughput: millions of micro-simulations per second?
* Bursty inference?
* Highly flexible programming model
    * Dynamic task creation: new tasks can be launched during program execution (in contrast, static dataflow systems require the task graph to be specified upfront before execution) 
    * Arbitrary task dependency
    * Asynchrony: e.g. the duration of different simulations vary a lot depending on the actions taken, update the policy as soon as a simulation finishes
    * Stateful computation: tasks may operate on stateful objects (e.g. simulator, neural network weights) 
* Anything else?

## Study Case: Ray framework from RiseLab
Ray is a distributed execution framework for RL applications. At the very high-level, Ray appears like a DSL embedded in python and Ray programs can be read pretty much as single-threaded vanilla python programs.

### Key Concepts
Ray attempts to parallelize single-threaded python programs by introducing two new concepts:
* Remote Function (RF): stateless side-effect free (but may be non-deterministic) python functions made remotely executable
    * Asynchronous invocation: invoking an RF returns a future immediately
    * Arbitrary data dependency: futures returned by one RF can be passed to another RF as inputs to encode task dependencies
    * Nested invocation: an RF can invoke other RFs
    * Stateless: an RF gets its input data only from its arguments
    * NOT side-effect free (interestingly, the paper/doc claims otherwise): stateless != side-effect free; actor handles can be passed into RFs and used to invoke actor methods (e.g. [asynchronous parameter server](http://ray.readthedocs.io/en/latest/example-parameter-server.html))
    * Non-deterministic: e.g. `train_policy` is an RF but there is no guarantee that it will return the same model every time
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

### Questions on Programming Model
Who can invoke a remote function?
Anyone can invoke a remote function:
* Driver program
* Remote function
* Actor method

Who can invoke an actor method?
Anyone with an actor handle. And actor handles can be passed around (at least experimentally).

Can actors communicate with each other?
I guess an actor method can invoke another actor's method if it has a handle to the other actor. But I am not yet sure if it's useful in practice or its implication on fault-tolerance.

Examples of using actor?
* [3rd-party simulator](http://ray.readthedocs.io/en/latest/actors.html#a-more-interesting-actor-example):
* [Neural network](http://ray.readthedocs.io/en/latest/actors.html#using-gpus-on-actors):
* [Parameter server](http://ray.readthedocs.io/en/latest/example-parameter-server.html):
* [Streaming MapReduce](http://ray.readthedocs.io/en/latest/example-streaming.html)

### Examples Made Simple
The Ray paper gives three abstracted examples to illustrate how easy it is to program in Ray:
* Evolution Strategies
* Tree Reduce
* Hyperparameter Search

## Discussion
* Where do other existing frameworks (Spark?) fall short in supporting RL applications?

* What restriction does the Ray framework put on the programs?
    * Single-threaded programming?