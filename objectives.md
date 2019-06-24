# Objectives

## A Polyglot Metalanguage
Lingua Franca (LF) allows for the definition and composition of [[reactors]], whose functionality, decomposed in reactions, may be defined in any of a suite of target languages. Reactors are similar to actors, software components that send each other messages, but unlike classical actors, messages are timestamped, and concurrent composition of reactors is deterministic. LF itself is just a composition language, used to wrap functionality given in a target language. It is not a complete programming language. LF describes the interfaces and composition of reactors.

The language and compiler infrastructure is very much under development, not yet mature enough for general use. Watch this space. An IDE based on Eclipse and Xtext have been developed, and the first target languages supported are C and JavaScript, but more are planned. To support a new target language, a code generator and a [[runtime]] capable of coordinating the execution of a composition of reactors must be developed.

The C runtime consists of under 1,000 lines of extensively commented code and occupies tens of kilobytes for a minimal application, making it suitable for deeply embedded applications. It has been tested on Linux, Windows, and Mac platforms, as well as some bare-iron platforms. On POSIX-compliant platforms, it supports multithreaded execution, automatically exploiting multiple cores. It includes features for real-time execution and is particularly well suited to take advantage of platforms with predictable execution times, such as (PRET machines)[https://ptolemy.berkeley.edu/projects/chess/pret/].
The JavaScript runtime consists of about 5,000 lines of heavily commented code and runs under Node.js.

## Determinism
Interactions between reactors adhere to a timed discrete event semantics with a well-defined notion of simultaneity. One of the goals of target runtimes is to support parallel and distributed execution without allowing non-determinism unless it allowed explicitly by the programmer.
 
## Timing Predictability
Reactions may have delays and deadlines associated with them. In combination with WCET analysis of reactions, it should be possible to determine at compile time as to whether the imposed deadlines can be met. Of particular interest is to deploy reactors on platforms such as [FlexPRET](https://github.com/pretis/flexpret) and [Patmos](http://patmos.compute.dtu.dk/), which are designed for predictable timing; the WCET estimates for these architectures will be much tighter than currently possible with COTS microprocessors.


