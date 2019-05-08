The reactor C target combines a small runtime library with a C target language.

## Goals

A key goal of this target is to make it clear what is the minimum required to realize this model of computation.
For example, it looks like dynamic memory management (malloc/free) can be entirely avoided for some models,
and that we may be able to statically validate the conditions for such models.
This could be a very valuable property for certifiable, safety-critical software.

This project will also clarify what is needed from an underlying OS.
In particular, it demonstrates that threads are not needed, and it clarifies exactly what timing services are needed.

## Schedule function

This target provides a `schedule(action, time)` function with two arguments, an action and a time. For example

> **reactor** Test () {<br/>
> &nbsp;&nbsp;**input** x;<br/>
> &nbsp;&nbsp;**action** a;<br/>
> &nbsp;&nbsp;**reaction**(x) -&gt; a {=<br/>
> &nbsp;&nbsp;&nbsp;&nbsp;**schedule**(a, MSEC(200));<br/>
> &nbsp;&nbsp;=}<br/>
> &nbsp;&nbsp;...<br/>
> }

The action `a` will be triggered at a logical time 200 milliseconds after the arrival of input `x`.
The time value is required to be a `long long` and specifies the time in nanoseconds.
For convenience, macros like the `MSEC` macro above are provided to convert other time units into nanoseconds.
The provided macros are USEC (for microseconds), MSEC, SEC, MINUTE, HOUR, DAY, and WEEK.


