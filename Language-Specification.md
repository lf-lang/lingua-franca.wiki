This is a very tentative working document that we are trying to keep consistent with current compiler efforts.
To make changes, please create a ticket for it to start a discussion.
As soon as the discussion has been resolved and the ticket is closed, update the description below.*

## Overall Structure

A Lingua Franca file, which has a .lf extension, contains the following:
* One or more [**target** specifications](#target-specification).
* One or more [**import** statements](#import-statement).
* One or more [**reactor**](#reactor-block) blocks, which contain [**reaction** declarations](#reaction-declaration).

## Target Specification

A basic target specification has the form:

>  **target** *name*;

where *name* gives the name of some Lingua Franca target language.
The ones we are currently working with are:

* [**C**](writing-reactors-in-c): The target language is C, and the runtime framework is provided by the code generator.
* **Accessor**: The target language is JavaScript, and the runtime framework is the [accessors framework](http://accessors.org).

A target specification may contain optional parameters, the names and values of which depend on which
specific target you are using.  The syntax for specifying parameters is:

    target <targetName> (
        parameterName1 = <value>,
        parameterName2 = <value>,
        ...
    );

## Import Statement

An import statement has the form:

>  **import** *path*;

where *path* is a period-separated path to a specification for a reactor or composite that can be instantiated in a
[**composite**](#composite-block) block defined in this file.
How paths are resolved is target specific.
In the Accessor target, for example, the path can specify any accessor in the [accessors framework](http://accessors.org).


## Reactor Block

A **reactor** is a software component that reacts to input events, timer events, and internal events. Its reaction can consist of altering its own state, sending events to other reactors, or affecting the
environment through some kind of actuation or side effect.

The general structure of a reactor block is as follows:

> **reactor** *name* (*[parameters](#parameter-declaration)*) {<br/>
> &nbsp;&nbsp;*[input declarations](#input-declaration)*<br/>
> &nbsp;&nbsp;*[output declarations](#output-declaration)*<br/>
> &nbsp;&nbsp;*[timer declarations](#timer-declaration)*<br/>
> &nbsp;&nbsp;*[action declarations](#action-declaration)*<br/>
> &nbsp;&nbsp;*[reaction declarations](#reaction-declaration)*<br/>
> &nbsp;&nbsp; ... <br/>
> }

Inputs, outputs, timers, and actions all have names, and the names are required to be distinct from one another.
If the reactor is named `Main` or `main`, then this reactor will be instantiated and run by the generated code.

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

> **reactor** Foo(period:**time**(100 msec)) {<br/>
> &nbsp;&nbsp; ... <br/>
> }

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

> **reactor** Foo(size:int(100)) {<br/>
> &nbsp;&nbsp; ... <br/>
> }

If, however, the type requires syntax special to the target language, then the type designator must be enclosed in the target-code delimiters `{= ... =}`. For example, the following can be used for the C target language to declare a parameter with a string type:

> **reactor** Foo(message:{=char*=}("Hello World")) {<br/>
> &nbsp;&nbsp; ... <br/>
> }

Similarly, if the value requires particular syntax from the target language, then it should also be enclosed in target-code delimiters `{= ... =}`. For example, for a target language that accepts a JSON datatype (like the Accessors target):

> **reactor** Foo(param:JSON({= [1, 2, 3, 4] =})) {<br/>
> &nbsp;&nbsp; ... <br/>
> }

For most targets, a parameter may be simply used by name in the body of a reaction. For example:

> **reactor** Const(value:int(0)) {<br/>
> &nbsp;&nbsp;**input** x:int; <br/>
> &nbsp;&nbsp;**output** y:int; <br/>
> &nbsp;&nbsp;**reaction**(x) -> y {<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;set(y, value); <br/>
> &nbsp;&nbsp;}<br/>
> }

This reactor, given any input event `x` will produce an output `y` with value given by the `value` parameter.

### Input Declaration

### Output Declaration

### Timer Declaration
A timer, like an input and an action, causes reactions to be invoked. Unlike an action, it is triggered automatically by the scheduler. This declaration is used when you want to invoke reactions once at specific times or periodically.
A timer declaration has the form:

> **timer** *name*(*offset*, *period*);

For example,

> `timer foo(10 ms, 100 ms);`

This specifies a timer named "foo" that will first trigger 10 milliseconds after the start of execution and then repeatedly trigger at intervals of 100 ms.  The units are optional, and if they are not included, then the number will be interpreted in a target-dependent way. 
The units supported are the same as in [parameter declarations](#parameter-declaration) described above.

The times specified are logical times. Specifically, if two timers have the same *offset* and *period*, then they are logically simultaneous.  No observer will be able to see that reactions to one of the timers have been executed without
the reactions to the other timer also having been executed.
Even though these are logical times, the runtime system will make an effort to align those times to physical times.
Such alignment can never be perfect, and its accuracy will depend on the execution platform.

Both arguments are optional, with both having default value zero. 
An *offset* of zero or greater and specifies the minimum time delay between the time at the start of execution
and when the action is triggered.
The *period* is zero or greater, where a value of zero specifies that the reactions should be triggered exactly once,
whereas a value greater than zero specifies that they should be triggered repeatedly with the period given.

### Action Declaration

An **action**, like an input, can cause reactions to be invoked.
Whereas inputs are provided by other reactors, actions are enabled by this reactor itself,
either in response to some observed external event or as a delayed response to some input event.
The action can be enabled by a reactor by invoking the [**schedule** function](#schedule-function) in a reaction
or in an asynchronous callback that has been set up in a reaction.

An action declaration has any of the following four forms:

   **action** *name*
   **action** *name*(*mindelay*);
   **action** *name*(*mindelay*):*type*;
   **action** *name*:*type*;

If a *mindelay* is given, then it specifies a *minimum delay*, the minimum time that must elapse between when the
action is enabled and when it triggers.
The default *mindelay* is zero (see [Superdense Time](#superdense-time) below for the meaning of this).


To trigger reactions associated with this action, use the [**schedule** function](schedule-function).

### Superdense Time

The temporal semantics of Lingua Franca represents time using two numbers, not one, a **metric time** and a
**microstep**.  Two logical times can have the same metric time *t*, but they are not logically
simultaneous if they have different microsteps.

### Contained Reactors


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
