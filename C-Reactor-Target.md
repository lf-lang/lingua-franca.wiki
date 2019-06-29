# Goals

The C reactor target combines a small runtime library with a C target language.

A key goal of this target is to make it clear what is the minimum required to realize this model of computation.
For example, it looks like dynamic memory management (malloc/free) can be entirely avoided for some models,
and that we may be able to statically validate the conditions for such models.
This could be a very valuable property for certifiable, safety-critical software.

This project will also clarify what is needed from an underlying OS.
In particular, it demonstrates that threads are not needed to realize the semantics, but can be exploited to achieve parallelism, for example on multicore machines, and it clarifies exactly what timing services are needed.

# C Target Parameters

To have Lingua Franca generate C code, start your `.lf` file with the following target specification:

    target C;

A C target specification may optionally include the following parameters:

* ```threads```: The number of threads to create to run reactions.
* ```compile```: specifying the command to use to compile the generated code.
* ```run```: specifying the command to use to run the compiled code.

For example, for the C target, in a source file named Foo.lf, you might specify:

    target C (
        threads = 4,
        compile = "cc Foo.c pqueue.c reactor_threaded.c -o Foo",
        run = "./Foo -fast -stop 10 secs"
    );

The ```threads``` parameter requests that the generated code create four threads, a good choice for a four-core machine because, modulo dependencies, reactions may be able to execute in parallel.

The ```compile``` command given above is actually the default command, so it need not be specified at all.
But specifying a ```compile``` command may be useful if your code or execution platform require some specialization.
The code generator will produce the ```Foo.c``` file in a target directory.
If you are using the xtext-based IDE, the target directory is named ```src-gen```, next to the ```src``` directory containing the LF code.
The code generator will also copy into that directory the needed ```pqueue.c``` and ```rector_threaded.c``` files.
The ```rector_threaded.c``` provides the multithreaded runtime framework.
If the ```threads``` option is not given, then a file called ```rector.c``` is used instead.
In that case, everything runs in a single thread, and asynchronous callbacks are not supported.

The above compile command causes the executable code to go into a file named ```Foo```.
The run command specifies to execute the file as fast as possible, ignoring timing delays, and to stop after 10 seconds of logical time have elapsed.  The command-line options are:

* ```-fast```: Do not wait for physical time to match logical time.
* ```-stop <duration> <units>:``` Stop execution after the specified amount of logical time has elapsed.
* ```-wait```: Do not stop execution even if there are no events to process. Just wait. This is useful if there are asynchronous callbacks that may later generate events.
* ```-threads <n>```: Create <n> threads to run reactions. Ideally, <n> matches the number of available cores. 

# Writing Reactors in C

C is not a safe language. There are many ways that a programmer can circumvent the semantics of Lingua Franca and introduce nondeterminism and illegal memory accesses. For example, it is easy for a programmer to mistakenly send a message that is a pointer to data on the stack. The destination reactors will very likely read invalid data. It is also easy to create memory leaks, where memory is allocated and never freed. Here, we provide some guidelines for a style for writing reactors that will be safe.

## Scheduling Delayed Reactions

This target provides a `schedule(action, time, payload)` function with three arguments, an action, a time, and a payload. 
Consider the following reactor:

    target C;
    reactor Schedule {
        input x:int;
        action a;
        reaction(x) -> a {=
            schedule(a, MSEC(200), NULL);
        =}
        reaction(a) {=
            interval_t elapsed_time = get_elapsed_logical_time();
            printf("Action triggered at logical time %lld nsec after start.\n", elapsed_time);
        =}
    }

When this reactor receives an input `x`, it calls `schedule()`, specifying the action `a` to be triggered,
the logical time offset (200 msec), and no payload.
The action `a` will be triggered at a logical time 200 milliseconds after the arrival of input `x`.
This will trigger the second reaction, which will use the `get_elapsed_logical_time()` function to
determine how much logical time has elapsed since the start of execution.

## Time

The time value given as the second argument to `schedule()` is a `long long`
(aka `interval_t`, a type defined in `reactor.h`)
that specifies a time interval in nanoseconds.
For convenience, macros like the `MSEC` macro used above are available to the C
programmer to convert time units into the required nanoseconds.
The provided macros are USEC (for microseconds), MSEC, SEC, MINUTE, HOUR, DAY, and WEEK.

If the specified delay is zero, then the action `a` will be triggered one **microstep** later in **superdense time**.
The temporal semantics of Lingua Franca represents time using two numbers, not one, a **metric time** and a
**microstep**.  Two distinct logical times can have the same metric time *t* as long as they have different microsteps.
Hence, if the input `x` arrives at metric logical time *t*, and you call `schedule()` as follows:

    schedule(a, 0, NULL);

then when a reaction to `a` is triggered, the input `x` will be absent.
The reaction to `x` and the reaction to `a` occur at the same metric time *t*, but separated by one microstep,
so these two reactions are *not* logically simultaneous.

The metric time is visible to the user and can be obtained in a reaction using either
`get_elapsed_logical_time()`, as above, or `get_logical_time()`.
The latter function also returns a `long long`
(aka `instant_t`, a type defined in `reactor.h`),
but its meaning is now the time elapsed since January 1, 1970 in nanoseconds.
Note that this measure of time will overflow in approximately the year 2262.

## Payloads on Delayed Actions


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
