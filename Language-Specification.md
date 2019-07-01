A Lingua Franca file, which has a .lf extension, contains the following:
* One or more [**target** specifications](#target-specification).
* Zero or more [**import** statements](#import-statement).
* One or more [**reactor**](#reactor-block) blocks, which contain [**reaction** declarations](#reaction-declaration).

If one of the reactors in the file is named `Main` or `main`, then the file defines an executable application.
Otherwise, it defines one or more library reactors that can be imported into other LF files.
For example, an LF file might be structured like this:

    target C;
    reactor A {
        output y;
        ...
    }
    reactor B {
        input x;
        ...
    }
    reactor Main {
        a = new A();
        b = new B();
        a.y -> b.x;
    }

This specifies two reactors, one of which sends messages to the other.

## Time

Lingua Franca has a notion of logical time, where every message occurs at a logical instant
and reactions to messages are logically instantaneous.
At a logical time instant, each reactor [input](#input-declaration) will either have a message
(the input is **present**) or will not (the input is **absent**).
[Reactions](#reaction-declaration) belonging to the reactor may be **triggered** by a present input.
Reactions may also be triggered by [timers](#timer-declaration) or [actions](#action-declaration).
A reaction may produce [outputs](#output-declaration), in which case, inputs to which the output is **connected**
will become present at the same logical time instant.
Outputs, therefore, are **logically simultaneous** with the inputs that cause them.
A reaction may also **schedule** [actions](#action-declaration) which will trigger reactions
of the same reactor at a *later* logical time.

Time in Lingua Franca is [superdense time](https://ptolemy.berkeley.edu/publications/papers/05/OperationalSemantics/),
meaning that a logical time may have the same numerical value but also be *strictly later* than another logical time.
When an [action](#action-declaration) is scheduled with a delay of zero, it occurs at such a strictly later time, one **microstep** later.
See the [actions description](#action-declaration) below.

At any logical time, if any two reactions belonging to the same reactor are triggered, they will be executed
atomically in the order in which they are defined in the reactor.
Dependencies across reactors will also result in sequential execution.
Specifically, if any reaction of reactor *A* produces an output that triggers a reaction of reactor *B*,
then *B*'s reaction will execute only after *A*'s reaction has completed execution.
Modulo these two ordering constraints, reactions may execute in parallel on multiple cores or even across networks.

Reactions are given in a **target language**, whereas inputs, outputs, actions, and the dependencies among them are defined
in Lingua Franca.  LF is, therefore, a kind of **coordination language** rather than a programming language.

## Target Specification

A target specification defines the target language and the runtime infrastructure to be used
in that target language. It has the form:

>  **target** *name*;

where *name* gives the name of some Lingua Franca target language.
The ones we are currently working with are:

* [**C**](writing-reactors-in-c): The target language is C, and the runtime framework is provided by the code generator to be linked with the generated code.
* **Accessor**: The target language is JavaScript, and the runtime framework is the [accessors framework](http://accessors.org).

A target specification may have optional parameters, the names and values of which depend on which
specific target you are using.  The syntax for specifying parameters is:

    target <targetName> (
        parameterName1 = <value>,
        parameterName2 = <value>,
        ...
    );

## Import Statement

An import statement has the form:

>  **import** *path*;

where *path* specifies either another Lingua Franca file or,
if the target supports it, a foreign component that can be wrapped as a reactor an instantiated.
a specification for a reactor or composite that can be [instantiated](#contained-reactors) inside a reactor
defined in the local file.

How paths are resolved is target specific.
In the Accessor target, for example, the path can specify any accessor in the [accessors framework](http://accessors.org)
by giving its fully qualified class name.
In the C target, the path is a reference to a Lingua Franca file relative to the location of the current file.


## Reactor Block

A **reactor** is a software component that reacts to input events, timer events, and internal events.
It has private state variables that are not visible to any other reactor.
Its reactions can consist of altering its own state, sending messages to other reactors, or affecting the
environment through some kind of actuation or side effect.

The general structure of a reactor block is as follows:

> **reactor** *name* (*[parameters](#parameter-declaration)*) {<br/>
> &nbsp;&nbsp;*[state declarations](#state-declaration)*<br/>
> &nbsp;&nbsp;*[input declarations](#input-declaration)*<br/>
> &nbsp;&nbsp;*[output declarations](#output-declaration)*<br/>
> &nbsp;&nbsp;*[timer declarations](#timer-declaration)*<br/>
> &nbsp;&nbsp;*[action declarations](#action-declaration)*<br/>
> &nbsp;&nbsp;*[reaction declarations](#reaction-declaration)*<br/>
> &nbsp;&nbsp; ... <br/>
> }

Inputs, outputs, timers, and actions all have names, and the names are required to be distinct from one another.
If the reactor is named `Main` or `main`, then this reactor will be instantiated and run by the generated code.
If an imported LF file contains a main reactor, that reactor is ignored.
Only reactors that not named `Main` or `main` are imported.
This makes it easy to create a library of reusable reactors that each come with a test case or demonstration
in the form of a main reactor.

A minimal Lingua Franca file with one reactor is this:

    target C; 
    reactor Main {
        timer t;
        reaction(t) {=
            printf("Hello World.\n");
        =}
    }

See the [C target documentation](Writing-Reactors-in-C#a-minimal-example) for details about this example.

### Parameter Declaration
A reactor class definition can define parameters as follows:

> **reactor** *ClassName*(*paramName1*:*type*(*value*), *paramName2*:*type*(*value*)) {<br/>
> &nbsp;&nbsp; ... <br/>
> }

The *type* of the parameter is a type in the target language, with one exception, the **time** type.
If the type is **time**, then the *value* is either `0` or a number annotated with time units.
For example,

    reactor Foo(period:time(100 msec)) {
        ...
    }

The following units are allowed:

* **nsec**: nanoseconds
* **usec**: microseconds
* **msec**: milliseconds
* **sec** or **secs**: seconds
* **minute** or **minutes**: 60 seconds
* **hour** or **hours**: 60 minutes
* **day** or **days**: 24 hours
* **week** or **weeks**: 7 days

For all types other than **time**, if the type designation is a simple identifier string, like 'int' or 'double', then it can be given simply using that string. For example:

    reactor Foo(size:int(100)) {
        ...
    }

If, however, the type requires syntax special to the target language, then the type designator must be enclosed in the target-code delimiters `{= ... =}`. For example, the following can be used for the C target language to declare a parameter with a string type:

    reactor Foo(message:{=char*=}("Hello World")) {
        ...
    }

Similarly, if the value requires particular syntax from the target language, then it should also be enclosed in target-code delimiters `{= ... =}`. For example, for a target language that accepts a JSON datatype (like the Accessors target):

    reactor Foo(param:JSON({= [1, 2, 3, 4] =})) {
        ...
    }

How a parameter is used in the body of a reaction depends on the target. For example,
in the [C target](writing-reactors-in-c#using-parameters), a `self` struct is provided that
contains the parameter values. The following example illustrates this:

    target C;
    reactor Gain(scale:int(2)) {
        input x:int;
        output y:int;
        reaction(x) -> y {=
            set(y, x * self->scale);
        =}
    }

This reactor, given any input event `x` will produce an output `y` with value equal to the input
scaled by the `scale` parameter.
The default value of the `scale` parameter is 2, but this can be changed when the `Gain` reactor is
[instantiated](#contained-reactors).
The `set()` is the mechanism provided by the [C target](Writing-Reactors-in-C#reaction-body) for setting the value
of outputs. The parameter `scale` and input `x` are just referenced in the C code by name.

### State Declaration

FIXME

### Input Declaration

An input declaration has the form:

> **input** *name*:*type*;

The `Gain` reactor given above provides an example. The *type* is just like parameter types.

### Output Declaration

An output declaration has the form:

> **output** *name*:*type*;

The `Gain` reactor given above provides an example. The *type* is just like parameter types.

### Timer Declaration
A timer, like an input and an action, causes reactions to be invoked. Unlike an action, it is triggered automatically by the scheduler. This declaration is used when you want to invoke reactions once at specific times or periodically.
A timer declaration has the form:

> **timer** *name*(*offset*, *period*);

For example,

    timer foo(10 ms, 100 ms);

This specifies a timer named `foo` that will first trigger 10 milliseconds after the start of execution and then repeatedly trigger at intervals of 100 ms.  The units are optional, and if they are not included, then the number will be interpreted in a target-dependent way. 
The units supported are the same as in [parameter declarations](#parameter-declaration) described above.

The times specified are logical times. Specifically, if two timers have the same *offset* and *period*, then they are logically simultaneous.  No observer will be able to see that one timer has triggered and the other has not.
Even though these are logical times, the runtime system will make an effort to align those times to physical times.
Such alignment can never be perfect, and its accuracy will depend on the execution platform.

Both arguments are optional, with both having default value zero. 
An *offset* of zero or greater and specifies the minimum time delay between the time at the start of execution
and when the action is triggered.
The *period* is zero or greater, where a value of zero specifies that the reactions should be triggered exactly once,
whereas a value greater than zero specifies that they should be triggered repeatedly with the period given.

To cause a reaction to be invoked at the start of execution, to initialize the reactor, for example, you can use a timer as follows:

    reactor Foo {
        timer start;
        reaction(start) {=
            ... perform initialization ...
        =}
    }

### Action Declaration

An **action**, like an input, can cause reactions to be invoked.
Whereas inputs are provided by other reactors, actions are scheduled by this reactor itself,
either in response to some observed external event or as a delayed response to some input event.
The action can be scheduled by a reactor by invoking the [**schedule** function](#schedule-function) in a reaction
or in an asynchronous callback that has been set up in a reaction.

An action declaration has any of the following four forms:

>   **action** *name*</br>
>   **action** *name*(*mindelay*);</br>
>   **action** *name*(*mindelay*):*type*;</br>
>   **action** *name*:*type*;</br>

In addition to these forms, the action declaration may have the keyword **physical** before **action**, as in

>   **physical** **action** *name*</br>

If the **physical** keyword is not given, then the timestamp of the action is relative to the logical time at
which the action is scheduled.
An action is scheduled when either a reaction or some other function calls the [**schedule** function](schedule-function).
Recall that logical time does not elapse during the execution of a reaction, and hence, if schedule() is called
in a reaction, the logical time of the action will be relative to the logical time of whatever triggered the reaction.
The schedule() function, however, may be called asynchronously by any other code executing as part of the application.
It may not be part of a reaction.
A typical use case is that some I/O device (a network interface or a sensor, for example) raises an interrupt request,
and as part of servicing the interrupt, calls schedule().
This can happen during the execution of a reaction at a logical time or between logical times.
If the **physical** keyword is not given, then the action will be timestamped relative to the most
recent logical time.

If the **physical** keyword is given, then the physical clock on the local platform is used to assign a timestamp
to the action when it is enabled. Specifically, the assigned timestamp will be relative to the *larger* of the
current physical time and the current logical time. (Note that most targets will normally ensure that logical
time never exceeds physical time unless faster-than-real-time behavior is explicitly requested.)

Regardless of whether the **physical** keyword is given, the logical time of the action will always be strictly
greater than the logical time at which it is scheduled.
How much greater depends on the *delay* parameter [**schedule** function](schedule-function) and
the *mindelay* parameter in the action declaration.
If a *mindelay* is given, then it specifies a *minimum delay*, the minimum logical time that must elapse between when the
action is enabled and when it triggers.
The default *mindelay* is zero.
If the *delay* parameter to the schedule function and the *mindelay* parameter are both zero
and the **physical** keyword is not given, then the action is timestamped one microstep later
(in superdense time, see the [Time](#Time) section above) than current physical time.

### Actions With Payloads

If an action is declared with a *type*, then it can carry a **payload**,
a data value passed to the [**schedule** function](schedule-function).
This payload will be available to any reaction that is triggered by the action.
The specific mechanism, however, is target-language dependent.
See the [C target](Writing-reactors-in-C#actions-with-payloads) for an example.

### Contained Reactors
FIXME

## Reaction Declaration

A reaction is defined within a reactor using the following syntax:

> **reaction**(*triggers*) *uses* -> *produces* {=<br/>
> &nbsp;&nbsp; ... target language code ... <br/>
> =}

The *triggers*, *uses*, and *produces* are all optional.
A simple example appears in the "hello world" example given above:

        reaction(t) {=
            printf("Hello World.\n");
        =}

In this example, `t` is a trigger (a timer named `t`).
When that timer fires, the reaction will be invoked.
Triggers can be [timers](#timer-declaration),
[inputs](#input-declaration), or
[actions](#action-declaration).
A comma-separated list of triggers can be given, in which case any of the specified triggers can trigger the reaction.
If, at any logical time instant, more than one of the triggers fires, the reaction will nevertheless be invoked only once.

The *uses* field specifies [inputs](#input-declaration) that the reaction observes but that do not trigger the reaction.
This field can also be a comma-separated list of inputs.

The *produces* field, occurring after the right arrow, declares which
[outputs](#output-declaration) and
[actions](#action-declaration)
the target code *may* produce.
These declarations make it *possible* for the reaction to send outputs or enable actions,
but they do not *require* that the reaction code do that.

### Target Code

The body of the reaction is code in the target language surrounded by `{=` and `=}`.
This code is not parsed by the Lingua Franca compiler.
It is used verbatim in the program that is generated.

The target provides language-dependent mechanisms for referring to inputs, outputs, and actions in the target code.
These mechanisms can be different in each target language, but all target languages
provide the same basic set of mechanisms. These mechanisms include:

* Obtaining the current logical time (logical time does not advance during the execution of a reaction, so the execution of a reaction is logically instantaneous).
* Determining whether inputs are present at the current logical time and reading their value if they are. If a reaction is triggered by exactly one input, then that input will always be present. But if there are multiple triggers, or if the input is specified in the *uses* field, then the input may not be present when the reaction is invoked.
* Setting output values. Reactions in a reactor may set an output value more than once at any instant of logical time, but only the last of the values set will be sent on the output port.
* Scheduling future actions.

See the [C target](Writing-Reactors-in-C#Reaction-Body) for an example of how these things are specified in C.

### Schedule Function

### Asynchronous Callbacks
