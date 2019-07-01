# Overview of Lingua Franca

## A Polyglot Metalanguage
Lingua Franca (LF) allows for the definition and composition of [[#reactors]], whose functionality, decomposed into [reactions](language-specification#reaction-declaration), may be defined in any of a suite of target languages. Reactors are similar to actors, software components that send each other messages, but unlike classical actors, messages are timestamped, and concurrent composition of reactors is deterministic. LF itself is just a composition language, used to wrap functionality given in a target language. It is not a complete programming language. LF describes the interfaces and composition of reactors.

The language and compiler infrastructure is very much under development, not yet mature enough for general use. Watch this space. An IDE based on Eclipse and Xtext have been developed, and the first target languages supported are C and JavaScript, but more are planned. To support a new target language, a code generator and a [[runtime]] capable of coordinating the execution of a composition of reactors must be developed.

The C runtime consists of under 1,000 lines of extensively commented code and occupies tens of kilobytes for a minimal application, making it suitable for deeply embedded platforms. It has been tested on Linux, Windows, and Mac platforms, as well as some bare-iron platforms. On POSIX-compliant platforms, it supports multithreaded execution, automatically exploiting multiple cores while preserving determinism. It includes features for real-time execution and is particularly well suited to take advantage of platforms with predictable execution times, such as [PRET machines](https://ptolemy.berkeley.edu/projects/chess/pret/).

The JavaScript runtime consists of about 5,000 lines of heavily commented code and runs under Node.js and Java's Nashorn infrastructure. It is based on a legacy framework called (Accessors)[https://ptolemy.berkeley.edu/accessors/] and is able to leverage an extensive library of reusable Accessors, automatically converting them to reactors.

## Reactors
Reactors are informally described via the following principles:

1. /Components/ — Reactors can have input ports, actions, and clocks, all of which are triggers. They can also have output ports, local state, and an ordered list of reactions.
2. /Composition/ — A composite is a reactor that contains other reactors and manages their connections. The connections define the flow of messages, and two reactors can be connected only if they are contained in the same composite. An output port may be connected to multiple input ports, but an input port can only be connected to one output port.
3. /Events/ — Messages sent from one reactor to another, and clock and action events each have a timestamp, a value on a logical time line. These are timestamped events that can trigger reactions. Each port, clock, and action can have at most one such event at any logical time. An event may carry a value that will be passed as an argument to triggered reactions.
4. /Reactions/ — A reaction is a procedure in a target language that is invoked in response to a trigger event, and only in response to a trigger event. A reaction can read input ports, even those that do not trigger it, and can produce outputs, but it must declare all inputs that it may read and output ports to which it may write. All inputs that it reads and outputs that it produces bear the same timestamp as its triggering event. I.e., the reaction itself is logically instantaneous, so any output events it produces are logically simultaneous with the triggering event (the two events bear the same timestamp).
5. /Flow of Time/ — Successive invocations of any single reaction occur at strictly increasing logical times. Any messages that are not read by a reaction triggered at the timestamp of the message are lost.
6. /Mutual Exclusion/ — The execution of any two reactions of a reactor are mutually exclusive (atomic with respect to one another). Moreover, any two reactions that are invoked at the same logical time are invoked in the order specified by the reactor definition. This avoids race conditions between reactions accessing the reactor state variables.

## Time
Lingua Franca has a notion of logical time, where every message occurs at a logical instant and reactions to messages are logically instantaneous. At a logical time instant, each reactor [input](#input-declaration) will either have a message (the input is **present**) or will not (the input is **absent**). [Reactions](#reaction-declaration) belonging to the reactor may be **triggered** by a present input. Reactions may also be triggered by [timers](#timer-declaration) or [actions](#action-declaration). A reaction may produce [outputs](#output-declaration), in which case, inputs to which the output is **connected** will become present at the same logical time instant. Outputs, therefore, are **logically simultaneous** with the inputs that cause them. A reaction may also **schedule** [actions](#action-declaration) which will trigger reactions of the same reactor at a *later* logical time.

Time in Lingua Franca is [superdense time](https://ptolemy.berkeley.edu/publications/papers/05/OperationalSemantics/), meaning that a logical time may have the same numerical value but also be *strictly later* than another logical time. When an [action](#action-declaration) is scheduled with a delay of zero, it occurs at such a strictly later time, one **microstep** later. See the [actions description](#action-declaration) below.

At any logical time, if any two reactions belonging to the same reactor are triggered, they will be executed
atomically in the order in which they are defined in the reactor. Dependencies across reactors will also result in sequential execution. Specifically, if any reaction of reactor *A* produces an output that triggers a reaction of reactor *B*, then *B*'s reaction will execute only after *A*'s reaction has completed execution. Modulo these two ordering constraints, reactions may execute in parallel on multiple cores or even across networks.

Reactions are given in a **target language**, whereas inputs, outputs, actions, and the dependencies among them are defined in Lingua Franca.  LF is, therefore, a kind of **coordination language** rather than a programming language.

## Real-Time Systems
Reactions may have delays and deadlines associated with them. In combination with execution-time analysis of reactions, it should be possible to determine at compile time whether the imposed deadlines can be met, although these analysis tools have not yet been developed. Of particular interest is to deploy reactors on platforms such as [FlexPRET](https://github.com/pretis/flexpret) and [Patmos](http://patmos.compute.dtu.dk/), which are designed for predictable timing; execution-time estimates for these architectures will be much tighter than currently possible with ordinary microprocessors.


