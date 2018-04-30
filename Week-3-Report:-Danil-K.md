# Week 3 

This weeks worth was dedicated to learning Hadoop, clojure and Cascalog syntax. Nathan Marz's talk has been invaluable. Below are notes I took during my studies. Avi and myself have brainstormed on what we want to with data as well as how to. Solid knowledge of higher-order functions have helped us to come with an elegant solution on the whiteboard. 

### Remaining Tasks:

* Translate psedocode into clojiure
* Fix things that will break.
* Write report.
* Write Bash script.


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
    * Example: `(* ?x ?x :> ?x)` predicate will be true only of a product of x * x will be the same i.e. x has to be 0 or 1.
* Four types of predicates in Cascalog:
    * Functions - define constraint between a set of inputs and a set of outputs.   
        * Example: Addition and Multiplication
    * Filters - define constraint just on a set of inputs.
        * Example: greater/less than
    * Aggregators - define computation on a group of tuples
    * Generators: *finite sources of tuples*
        * Example: Closure vector of tuples.

**Syntax:**

``(?<- (stdout) [?person] (age ?person ?age) (< ?age 30))``

Syntax breakdown:

* ``?<-`` - Define and execute a query
* ``(stdout)``- where to emit results
* `[?person]` - output variables
* `(age ?person ?age)` - generator *predicate*
* `(< ?age 30)` - filter *predicate*