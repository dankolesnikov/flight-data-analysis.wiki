# Week 3 

## Learning Hadoop and Cascalog
> Resource: [Cascalog: Making Data Processing Fun Again - Nathan Marz
](https://www.youtube.com/watch?v=7qq_PmwplEc) 
### Hadoop Notes
* Hadoop MapReduce - system for doing large scale batch processing.
   * Write Jobs in terms of MapReduce paradigm.
   * Hadoop will automatically scale the computation across the nodes in your cluster.
   * Hadoop is fault-tolerant: if any of the machines goes down - hadoop will take care of it.
   * Problem with Hadoop(MapReduce paradigm) is whenever we try to perform complex computations, it becomes very hard and tedious to express logic in the MapReduce paradigm. Code becomes verbose.

### Cascalog Notes   
* Cascalog allows to apply **abstration** and **composition** techniques to data processing.
* Predicates are the heart of Cascalog.
* Variables are prefixed with ? or !
* Wrong to think of **predicates** as functions that take an input and produce an output.
* Think of **predicates** as defining a constraint between a set of inputs and a set of outputs.
    * Example: ```(* ?x ?x :> ?x)```