# Lingua Franca Language Specification

*This is a very tentative working document that we are trying to keep consistent with current compiler efforts.
To make changes, please create a ticket for it to start a discussion.
As soon as the discussion has been resolved and the ticket is closed, update the description below.*

## Overall Structure

A Lingua Franca file, which has a .lf extension, contains the following:
* One or more [**target** specifications](#target-specification).
* One or more [**import** statements](#import-statement).
* One or more [**reactor**](#reactor-block) and/or [**composite**](#composite-block) blocks.

## Target Specification

A target specification has the form:

>  **target** *name*;

where *name* gives the name of some Lingua Franca target language.
The ones we are currently working with are:

* **Accessor**: The target language is JavaScript, and the runtime framework is the [accessors framework](http://accessors.org).

**FIXME**: Add to this list.
**FIXME**: This needs to link to a page that gives target-specific documentation.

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
> &nbsp;&nbsp; ... <br/>
> }

### Input Declaration

### Output Declaration

### Timer Declaration
A timer, like an input and an action, causes reactions to be invoked. Unlike an action, it is triggered automatically by the scheduler. This declaration is used when you want to invoke reactions once at specific times or periodically.
A timer declaration has the form:

> **timer** *name*(*offset*, *period*);

Both arguments are optional, with both having default value zero. 
An *offset* of zero or greater and specifies the minimum time delay between the time at the start of execution
and when the action is triggered.
The *period* is zero or greater, where a value of zero specifies that the reactions should be triggered exactly once whereas a value greater than zero specifies that they should be triggered with a period no less than
the specified amount, starting at the time of the first triggering.

### Action Declaration

An internal action, like an input, can cause reactions to be invoked.
Whereas inputs are provided by other reactors, internal actions are caused by this reactor itself, either in response to some observed external event or as a delayed response to some input event.
The action is initiated by a reactor by invoking the [**schedule** function](#schedule-function) in a reaction
or in an asynchronous callback that has been set up in a reaction.
An action declaration has the form:

   **action** *name*(*offset*, *period*);

Both arguments are optional, with both having default value zero. 
The *offset* is zero or greater and specifies the minimum time delay between when the action is requested
and when the action is triggered.
The *period* is zero or greater, where a value of zero specifies that the action should be triggered exactly once
whereas a value greater than zero specifies that it should be triggered with a period no less than
the specified amount, starting at the time of the first triggering. If an action is scheduled from within a reaction (as opposed to from within an asynchronous callback), the resulting event will occur one microstep 
later. This rules out zero-delay feedback.

## Composite Block
If a composite is named `Main` or `main`, then this specifies that it should be instantiated and run by the generated code.

## Schedule Function
