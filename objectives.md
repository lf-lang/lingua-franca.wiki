# Objectives

## Polyglotism
Lingua Franca is allows for the definition and composition of [[reactors]], whose functionality, decomposed in reactions, may be treated like a black box and may be defined in an arbitrary target language. A target must provide a code generator and a [[runtime]] capable of coordinating the execution of a composition of reactors. We refer this this entity as the [[scheduler]].

## Determinism
Interactions between reactors adhere to a timed discrete event semantics with a well-defined notion of simultaneity. One of the goals of target runtimes is to support parallel and distributed execution without allowing non-determinism unless it allowed explicitly by the programmer.
 
## Timing Predictability
Reactions may have delays and deadlines associated with them. In combination with WCET analysis of reactions, it should be possible to determine at compile time as to whether the imposed deadlines can be met. Of particular interest is to deploy reactors on platforms such as [FlexPRET](https://github.com/pretis/flexpret) and [Patmos](http://patmos.compute.dtu.dk/), which are designed for predictable timing; the WCET estimates for these architectures will be much tighter than currently possible with COTS microprocessors.


