# Motivation
Address new AI application requirements (fast, distributed, learn from the environment)
# Key Features (contributions)
* Unified framework for training, simulation, and serving
* Separate states to sharded control metadata store from stateless components
* Bottom-up distributed scheduling strategy for scalability
* Unify the actor and task-parallel abstractions on top of a dynamic task execution engine (?)
# Architecture
## Application layer
* Driver
* Worker 
* Actor
##  System layer
* Global Control Store
* Bottom-Up Distributed Scheduler
* In-Memory Distributed Object Store
# Programming and Compute Model

# Use Case, Evaluation
# Ecosystem
* RaySGD, Ray Tune, Ray Serve, RLlib, Cluster Launcher
* Ray on Public cluster
* Ray on cluster manager (Kubernetes)
# Reference
[1]Ray: A Distributed Framework for Emerging AI Applications
https://arxiv.org/abs/1712.05889

