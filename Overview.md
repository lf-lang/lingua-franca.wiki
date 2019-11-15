# Overview

Lingua Franca (LF) allows for the definition and composition of [reactors](#reactors), whose functionality, decomposed into [reactions](language-specification#reaction-declaration), may be defined in any of a suite of target languages. Reactors are similar to actors, software components that send each other messages, but unlike classical actors, messages are timestamped, and concurrent composition of reactors is deterministic. LF itself is just a polyglot composition language, used to wrap functionality given in a target language. It is not a complete programming language. LF describes the interfaces and composition of reactors. See our [publications](#references) on reactors and Lingua Franca.

The language and compiler infrastructure is very much under development. An IDE based on Eclipse and Xtext have been developed, and the first target languages supported are C and JavaScript, but more are planned. To support a new target language, a code generator and a [[runtime]] system capable of coordinating the execution of a composition of reactors must be developed.

The C runtime consists of about 1,000 lines of extensively commented code and occupies tens of kilobytes for a minimal application, making it suitable for deeply embedded platforms. It has been tested on Linux, Windows, and Mac platforms, as well as some bare-iron platforms. On POSIX-compliant platforms, it supports multithreaded execution, automatically exploiting multiple cores while preserving determinism. It includes features for real-time execution and is particularly well suited to take advantage of platforms with predictable execution times, such as [PRET machines](https://ptolemy.berkeley.edu/projects/chess/pret/).

The JavaScript runtime consists of about 5,000 lines of heavily commented code and runs under Node.js and Java's Nashorn infrastructure. It is based on a legacy framework called [Accessors](https://ptolemy.berkeley.edu/accessors/) and is able to leverage an extensive library of reusable Accessors, automatically converting them to reactors.

## Reactors
Reactors are informally described via the following principles:

1. *Components* — Reactors can have input ports, actions, and timers, all of which are triggers. They can also have output ports, local state, parameters, and an ordered list of reactions.
2. *Composition* — A reactor may contain other reactors and manage their connections. The connections define the flow of messages, and two reactors can be connected only if they are contained by the same reactor. An output port may be connected to multiple input ports, but an input port can only be connected to one output port.
3. *Events* — Messages sent from one reactor to another, and timer and action events each have a timestamp, a value on a logical time line. These are timestamped events that can trigger reactions. Each port, timer, and action can have at most one such event at any logical time. An event may carry a value that will be passed as an argument to triggered reactions.
4. *Reactions* — A reaction is a procedure in a target language that is invoked in response to a trigger event, and only in response to a trigger event. A reaction can read input ports, even those that do not trigger it, and can produce outputs, but it must declare all inputs that it may read and output ports to which it may write. All inputs that it reads and outputs that it produces bear the same timestamp as its triggering event. I.e., the reaction itself is logically instantaneous, so any output events it produces are logically simultaneous with the triggering event (the two events bear the same timestamp).
5. *Flow of Time* — Successive invocations of any single reaction occur at strictly increasing logical times. Any messages that are not read by a reaction triggered at the timestamp of the message are lost.
6. *Mutual Exclusion* — The execution of any two reactions of a reactor are mutually exclusive (atomic with respect to one another). Moreover, any two reactions that are invoked at the same logical time are invoked in the order specified by the reactor definition. This avoids race conditions between reactions accessing the reactor state variables.
7. *Determinism* — A Lingua Franca program is deterministic unless the reactions written in the target language explicitly introduce nondeterminism. Given the same input data, a composition of reactors has exactly one correct behavior. This makes Lingua Franca programs *testable*.
8. *Concurrency* — Dependencies between reactions are explicitly declared in a Lingua Franca program, and reactions that are not dependent on one another can be executed in parallel on a multicore machine. If the target provides a distributed runtime, using [Ptides](https://ptolemy.berkeley.edu/projects/chess/ptides/) for example, then execution can also be distributed across networks.

## Time
Lingua Franca has a notion of logical time, where every message occurs at a logical instant and reactions to messages are logically instantaneous. At a logical time instant, each reactor [input](#input-declaration) will either have a message (the input is **present**) or will not (the input is **absent**). [Reactions](#reaction-declaration) belonging to the reactor may be **triggered** by a present input. Reactions may also be triggered by [timers](#timer-declaration) or [actions](#action-declaration). A reaction may produce [outputs](#output-declaration), in which case, inputs to which the output is **connected** will become present at the same logical time instant. Outputs, therefore, are **logically simultaneous** with the inputs that cause them. A reaction may also **schedule** [actions](#action-declaration) which will trigger reactions of the same reactor at a *later* logical time.

In the C target,
a timestamp is an unsigned 64-bit integer which, on most platforms,
specifies the number of nanoseconds since January 1, 1970.
Since a 64-bit number has a limited range,
this measure of time instants will overflow in approximately the year 2554. 
When an LF program starts executing, logical time is (normally) set to the current physical time provided by the operating system.
(On some embedded platforms without real-time clocks, it will be set instead to zero.)

Time in Lingua Franca is actually [superdense time](https://ptolemy.berkeley.edu/publications/papers/05/OperationalSemantics/), meaning that a logical time may have the same numerical value but also be *strictly later* than another logical time. When an [action](#action-declaration) is scheduled with a delay of zero, it occurs at such a strictly later time, one **microstep** later. See the [actions description](#action-declaration) below.

At any logical time, if any two reactions belonging to the same reactor are triggered, they will be executed
atomically in the order in which they are defined in the reactor. Dependencies across reactors will also result in sequential execution. Specifically, if any reaction of reactor *A* produces an output that triggers a reaction of reactor *B*, then *B*'s reaction will execute only after *A*'s reaction has completed execution. Modulo these two ordering constraints, reactions may execute in parallel on multiple cores or even across networks.

Reactions are given in a **target language**, whereas inputs, outputs, actions, and the dependencies among them are defined in Lingua Franca.  LF is, therefore, a kind of **coordination language** rather than a programming language.

## Real-Time Systems
Reactions may have delays and deadlines associated with them. This information can be used to perform earliest deadline first (EDF) scheduling. Also, in combination with execution-time analysis of reactions, it should be possible to determine at compile time whether the imposed deadlines can be met, although these analysis tools have not yet been developed. Of particular interest is to deploy reactors on platforms such as [FlexPRET](https://github.com/pretis/flexpret) and [Patmos](http://patmos.compute.dtu.dk/), which are designed for predictable timing; execution-time estimates for these architectures will be much tighter than currently possible with ordinary microprocessors.

### Schedulability Analysis of LF Programs

 * Start with classic schedulability test: critical instant (Liu and Layland)
   * Possible not the worst-case?
   * Question: can not producing an output lead to a timing anomaly?
 * Classic schedulability analysis becomes messy when deadline with locks for communication (priority inversion, locking protocols to avoid it, recursive schedulability analysis)
   * We do not use shared data protected by locks +1
 * First (pessimistic) approach: all input events and timers fire at the same time, check all execution chains (reactions in actors) need to finish before the actuator deadlines.
 * Delays (timer, after, scheduled actions) break the dependency chain
   * Schedulability analysis can be broken up into sub-chains +1
 * For now assume no preemptions, this also enables WCET analysis of reactions
 * We could also use a big hammer: model the LF program as timed automata and do model checking (e.g., UupAal)

### Summary of Nov 15 call
 * Step 1: devise syntax for minimum inter-arrival time for actions (see issue # )
 * Step 2: implement EDF scheduler
 * Step 3: sketch out schedulability of single-threaded execution without preemption, no interrupts
 * Step 4: sketch out schedulability of single-threaded execution without preemption, with interrupts 
 * Step 5: sketch out schedulability of multi-threaded execution without preemption, with interrupts 
 * Step 6: sketch out schedulability of multi-threaded execution with preemption (this means we have to implement execution with multiple timelines first), with interrupts.





## To Do List

Lingua Franca is a work in progress. There is a great deal left to do. Some of the things we are working on include:

* Improvements to the C target:
  * Support startup and shutdown actions and fix tests to check in shutdown that something happened.
  * Better support for arrays and structs as messages.
  * Allow ahead of time computation (introducing a realtime keyword).
  * Better multicore execution (exploit more of the available parallelism by encoding dependencies).
  * Distributed execution based on Ptides.
  * Pluggable scheduler interface.
  * EDF scheduling on multicore.
  * Implement inheritance in the language.
  * Targeting PRET machines for real time.
  * WCET analysis and profiling.
  * Schedulability analysis
  * Patmos targeting.

* Applications
  * Automotive benchmarks from EMSOFT.
  * Machine learning inference, perhaps based on darknet for the C target.

* Improvements to the language:
  * Better syntax for pipelines, which allow parallel execution by having a logical time delay (which can be just a superdense time increment) between reactors. Currently, pipelines can be created using actions, but the syntax is awkward and pipelines are a common pattern.
  * Support Google’s Protobufs. Input and output data types could be given in .proto files. This would enable multilingual Lingua Franca application to communicate easily with one another.
  * Higher-order reactors (scatter/gather, map/reduce).
Implement mutations.

* New targets:
  * C++
  * Typescript/JavaScript
  * RUST
  * Python

* Academic Research:
  * Proof of determinism
  * Formal operational semantics
  * Verification of Lingua Franca programs

## References

### Published Papers

* Marten Lohstroh, Martin Schoeberl, Mathieu Jan, Edward Wang, Edward A. Lee "[Work-in-Progress: Programs with Ironclad Timing Guarantees](https://ptolemy.berkeley.edu/publications/papers/19/index.htm)," to appear, ACM SIGBED International Conference on Embedded Software (EMSOFT), New York, NY, October 13-18.

* Marten Lohstroh and Edward A. Lee, "[Deterministic Actors](https://ptolemy.berkeley.edu/publications/papers/19/Lohstroh_Lee_DeterministicActors_FDL_2019.pdf)," Forum on Design Languages (FDL), Southampton, UK, September, 2019.

* Marten Lohstroh, Martin Schoeberl, Andres Goens, Armin Wasicek, Christopher Gill, Marjan Sirjani, Edward A. Lee, "[Invited: Actors Revisited for Time-Critical Systems](https://ptolemy.berkeley.edu/publications/papers/19/LohstrohEtAl_Reactors_DAC_2019.pdf)," Design Automation Conference (DAC), June, 2019.

### Presentations

* Edward A. Lee, "[Actors Revisited for Predictable Systems](https://github.com/icyphy/lingua-franca/blob/master/presentations/Lee_ActorsRevisited_CyPhy.pdf)," Model-Based Design of Cyber-Physical Systems (CyPhy), New York, Oct. 17, 2019.

### Press Coverage

* "[Toward A Lingua Franca For Intelligent System Design](https://semiengineering.com/toward-a-lingua-franca-for-intelligent-system-design/)," by Frank Schirrmeister, *Semiconductor Engineering*, September 26, 2019.
