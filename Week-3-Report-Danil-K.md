# Week 3 

This weeks worth was dedicated to learning Hadoop, clojure and Cascalog syntax. Nathan Marz's talk has been invaluable. Below are notes I took during my studies. Avi and myself have brainstormed on what we want to with data as well as how to. Solid knowledge of higher-order functions have helped us to come with an elegant solution on the whiteboard. 

## Pseudo code:

Use higher-order functions.

Do this for departure delay and arrival delay separately.

1. Compute Average delay time(**ADT**) per carrier.
2. Build a map<ADT: double, Carrier: str>
3. Find 5 worst airlines from that map.
4. Do this for the last 5 years.
5. Did airlines improve?

If there is time left for the project we can explore reason for cancelation of the flight.

* **CancellationCode	reason for cancellation (A = carrier, B = weather, C = NAS, D = security)**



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

## Syntax:

### Example 1:
``(?<- (stdout) [?person] (age ?person ?age) (< ?age 30))``
Return all person objects whose age is less than 30.

Syntax breakdown:

* ``?<-`` - Define and execute a query
* ``(stdout)``- where to emit results
* `[?person]` - output variables
* `(age ?person ?age)` - generator *predicate*
* `(< ?age 30)` - filter *predicate*

### Juxt

> Takes a set of functions and returns a fn that is the juxtaposition
of those fns.  The returned fn takes a variable number of args, and
returns a vector containing the result of applying each fn to the
args (left-to-right).
((juxt a b c) x) => [(a x) (b x) (c x)]

Example:

`;; Extract values from a map, treating keywords as functions.
((juxt :a :b) {:a 1 :b 2 :c 3 :d 4})
;;=> [1 2]`

## Hours spent

Approx. 10 hr