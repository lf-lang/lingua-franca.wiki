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

   **target** *name*;

where *name* gives the name of some Lingua Franca target language.
The ones we are currently working with are:

* **Accessor**: The target language is JavaScript, and the runtime framework is the [accessors framework](http://accessors.org).

**FIXME**: Add to this list.
**FIXME**: This needs to link to a page that gives target-specific documentation.

## Import Statement

An import statement has the form:

   **import** *path*;

where *path* is a period-separated path to a specification for a reactor or composite that can be instantiated in a
[**composite**](#composite-block) block defined in this file.
How paths are resolved is target specific.
In the Accessor target, for example, the path can specify any accessor in the [accessors framework](http://accessors.org).

**FIXME**: Only got this far.
- [**clock**](#clock-declaration)
- `reaction`
  - denotes a [reaction def](#reaction-def)

## Reactor Def

## Input Decl

## Output Decl

## Action Decl

## Clock Declaration

**clock** *name*(*p*,*t*,*n*): Denotes a periodic action with the given *name*. The declaration can have zero to three parameters.
If zero parameters are given, then the clock will trigger exactly once at the logical start time of the execution.
Parameters:

- *p*: If given, then this specifies the period with which the clock will be triggered in whatever units the target language uses for the advancement of time. This is a positive number that may be required by the target language to be an integer.
- *t*: If given, then this specifies the offset from the logical start time of the execution at which the clock will begin executing. If this is not given, then the clock action begins firing at the logical start time. This is a non-negative number that may be required by the target language to be an integer.
- *n*: If given, then this specifies the number of times that the clock action will fire. This argument is required to be a positive integer.

