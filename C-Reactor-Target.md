# Goals

The C reactor target combines a small runtime library with a C target language.

A key goal of this target is to make it clear what is the minimum required to realize this model of computation.
For example, it looks like dynamic memory management (malloc/free) can be entirely avoided for some models,
and that we may be able to statically validate the conditions for such models.
This could be a very valuable property for certifiable, safety-critical software.

This project will also clarify what is needed from an underlying OS.
In particular, it demonstrates that threads are not needed to realize the semantics, but can be exploited to achieve parallelism, and it clarifies exactly what timing services are needed.

# Writing Reactors in C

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

# Implementation

## Included Libraries

The generated code includes the following standard C libraries, so there is no need for a reactor definition to explicitly include them if they are needed:

* stdio.h
* stdlib.h
* string.h
* time.h
* errno.h

## Representation of Time

Time is represented by a single C `long long`, which represents the number of nanoseconds that have elapsed since January 1, 1970. These numbers will overflow around the year 2262, so before that time, the implementation should be changed.

## Single Threaded Implementation

The strategy is to have two queues of pending accessor invocations, one that is sorted by time stamp (queue A) and one that is sorted by priority (queue B). Execution proceeds as follows:

1. At initialization, some accessors May call setTimeout or setInterval, which put entries on queue A.

2. Pull all items from queue A that have the same earliest time stamp and put them on queue B.

3. Wait until real time matches or exceeds that earliest time stamp (by calling Node’s native setTimeout).

4.  Execute accessors in order of priority from queue B.  If they produce outputs, this results in more events getting put on queue B.  If they call setTimeout, that puts an event on queue A, not B.

5. When queue B is empty, go to 2.
