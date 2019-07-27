# Introduction

Software Architecture Tactics as learned from the experts:

1. Design of Stateful Service?

Core library: ETCD. ETCD, is a key-value store that holds the shared state of the system. This state is a many-to-many relationship object that is shared among microservices that have high cohesion. The shared state is meant to increase coupling among modules that work together to maintain the state object of the overall system. 

2. Modifiability of system.

   - Modifiability revolves around Module.
Objective is to minimize coupling and increase cohesion. 

2a. Cohesion. Cohesion is about "Unity of Purpose".
2b. Coupling. Coupling is the probability that change in one module would lead to a change in other modules.

If there is more coupling among certain set of modules, then these modules must be arranged in a different manner that would increase cohesion among these modules.

**Tactic to improve cohesion:** Remove responsibilities that are unaffected by anticipated change. Things that do not change must be kept separately from the things that change. Common aspects of modules must be moved up in abstraction hierarchy.

**Tactic to reduce coupling:** If module A and B have high coupling, then place intermediaries of different sort between A and B

3. 