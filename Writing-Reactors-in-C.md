In the C reactor target for Lingua Franca, reactions are written in C and the code generator generates
a standalone C program that can be compiled and run on several platforms.
It has been tested on MacOS, Linux, Windows, and a few bare-iron embedded platforms.
The single-threaded version is the most portable, requiring only a handful of common C libraries
(see [Included Libraries](#included-libraries) below).
The multithreaded version requires the Posix thread library (`pthreads`) and transparently executes in parallel
on a multicore machine while preserving the deterministic semantics of Lingua Franca.

Note that C is not a safe language. There are many ways that a programmer can circumvent the semantics of Lingua Franca and introduce nondeterminism and illegal memory accesses. For example, it is easy for a programmer to mistakenly send a message that is a pointer to data on the stack. The destination reactors will very likely read invalid data. It is also easy to create memory leaks, where memory is allocated and never freed. Here, we provide some guidelines for a style for writing reactors that will be safe.

## A Minimal Example

A "hello world" reactor for the C target looks like this:

    target C; 
    main reactor Minimal {
        timer t;
        reaction(t) {=
            printf("Hello World.\n");
        =}
    }

The timer triggers at the start time of the execution causing the reaction to execute. This program can be found in a file called [Minimal.lf](https://github.com/icyphy/lingua-franca/tree/master/xtext/org.icyphy.linguafranca/src/test/C/Minimal.lf) in the [test directory](https://github.com/icyphy/lingua-franca/tree/master/xtext/org.icyphy.linguafranca/src/test/C), where you can also find quite a few more interesting examples. If you compile this using the [`lfc` command-line compiler](downloading-and-building#Command-Line-Tools) or the [Eclipse-based IDE](downloading-and-building#Download-the-Integrated-Development-Environment), then a generated file called Minimal.c plus supporting files will be put into a subdirectory called `src-gen`. In addition, the compiled C code will be put into a file called `Minimal` in a subdirectory called `bin`.  If you are in the test directory, you can run this code in a shell as follows:

    bin/Minimal

The resulting output should look something like this:

    Start execution at time Sat Jun 29 11:34:41 2019
    plus 958455000 nanoseconds.
    Hello World.
    Elapsed logical time (in nsec): 0
    Elapsed physical time (in nsec): 1014000

It is also possible to run the executable from within the Eclipse IDE.  To do this, bring up the menu on the green run button in the toolbar and select `External Tools Configurations...`.  Select `Program` and click the New Configuration button. Fill out the dialog as follows (the items are in the Variables menu, so you don't have to type them in):

<img alt="External Tools Configuration dialog box" src="https://github.com/icyphy/lingua-franca/blob/master/img/ExternalToolsConfiguration.png" width=600/>

You can then select the binary in the Project Explorer and, using the green Run button at the top, choose RunSelectedBinary. The output will go to the console.

## The C Target Specification

To have Lingua Franca generate C code, start your `.lf` file with the following target specification:

    target C;

A C target specification may optionally include the following parameters:

* ```threads```: The number of threads to create to run reactions.
* ```compile```: The command to use to compile the generated code.
* ```run```: The command to use to run the compiled code.

For example, for the C target, in a source file named Foo.lf, you might specify:

    target C (
        threads = 4,
        compile = "gcc -O2 Foo.c -o Foo",
        run = "bin/Foo -fast -timeout 10 secs"
    );

The ```threads``` parameter requests that the generated code create four threads, a good choice for a four-core machine because, modulo dependencies, reactions may be able to execute in parallel.

The ```compile``` command given above is actually the default command, so it need not be specified at all. But specifying a ```compile``` command may be useful if your code or execution platform requires some specialization.

If the `threads` option is not given, then the generated C code makes no use of a thread library. In that case, everything runs in a single thread, and asynchronous calls to `schedule()` are not supported (the `schedule()` function will not be thread safe).  If the `threads` option is given, even if you request only one thread, then thread-safe code is generated and `schedule()` may be called from any thread or even from an interrupt service routine.

The run command given above specifies to execute the file as fast as possible, ignoring timing delays, and to stop after 10 seconds of logical time have elapsed.

## Command-Line Arguments

The generated C program understands the following command-line arguments: 

* `-fast`:  Do not wait for physical time to match logical time. Instead, execute as fast as possible, letting logical time faster than physical time.
* `-timeout <duration> <units>`: Stop execution when logical time has advanced by the specified *duration*. The units can be any of nsec, usec, msec, sec, minute, hour, day, week, or the plurals of those.
* `-keepalive`: Do not stop execution even if there are no events to process. Just wait.
* `-threads <n>`: Executed in <n> threads if possible. This option is ignored in the single-threaded version.

Any other command-line arguments result in printing the above information.

## Imports

The [import statement](Language-Specification#import-statement) can be used to share reactor definitions across several applications. Suppose for example that we modify the above Minimal.lf program as follows and store this in a file called HelloWorld.lf:

    target C;
    reactor HelloWorld {
        timer t;
        reaction(t) {=
            printf("Hello World.\n");
        =}
    }
    main reactor HelloWorldTest {
        a = new HelloWorld();
    }

This can be compiled and run, and its behavior will be identical to the version above.
But now, this can be imported into another reactor definition as follows:

    target C;
    import HelloWorld.lf;
    main reactor TwoHelloWorlds {
        a = new HelloWorld();
        b = new HelloWorld();
    }

This will create two instances of the HelloWorld reactor, and when executed, will print "Hello World" twice.

Note that in the above example, the order in which the two reactions are invoked is undefined
because there is no causal relationship between them. In fact, if you modify the target specification to say:

    target C(threads = 2);

then you might see garbled output if the implementation of `printf` on your machine is not thread safe (most modern implementations *are* thread safe, so you are not likely to see this behavior).

A more interesting illustration of imports can be found in the ImportC.lf test case in the [test directory](https://github.com/icyphy/lingua-franca/tree/master/xtext/org.icyphy.linguafranca/src/test/C).

## Reaction Body

In the body of a reaction in the C target, inputs are simply referred to by name.
To determine whether an input is present, refer to the name of the input with the suffix `_is_present`. For example, the Determinism.lf test case in the [test directory](https://github.com/icyphy/lingua-franca/tree/master/xtext/org.icyphy.linguafranca/src/test/C)
includes the following reactor:

    reactor Destination {
        input x:int;
        input y:int;
        reaction(x, y) {=
            int sum = 0;
            if (x_is_present) {
                sum += x;
            }
            if (y_is_present) {
                sum += y;
            }
            printf("Received %d.\n", sum);
        =}
    }

The reaction refers to the inputs `x` and `y` by name and tests for their presence by
referring to the variables `x_is_present` and `y_is_present`.

FIXME: referring to outputs and actions.
getting logical time.
The schedule function is described [below](#Scheduling-Delayed-Reactions).

### Using Parameters
FIXME: Referring to parameters and state using self.

### Using State Variables
FIXME

## Timed Behavior

Timers are specified exactly as in the [Lingua Franca language specification](Language-Specification#timer-declaration). When working with time in the C code body of a reaction, however, you will need to know a bit about its internal representation.

The value of a time instant or interval is a nonnegative integer specifying a number of nanoseconds. An instant is the number of nanoseconds that have elapsed since January 1, 1970. An interval is the difference between two instants. When an LF program starts executing, logical time is (normally) set to the instant provided by the operating system.
(On some embedded platforms without real-time clocks, it will be set instead to zero.)

FIXME: Time is now uint64?
Time in the C target is a `long long`, which is (normally) a 64 bit number.
Since a 64-bit number has a limited range,
this measure of time instants will overflow in approximately the year 2262. 
For better code clarity, two types are defined in `reactor.h`,
`instant_t` and `interval_t`, which you can use for time instants and intervals respectively.
These are both equivalent to `long long`.

Working with nanoseconds can be tedious if you are interested in longer durations.
For convenience, a set of macros are available to the C
programmer to convert time units into the required nanoseconds.
For example, you can specify 200 msec in C code as `MSEC(200)` or two weeks as `WEEKS(2)`.
The provided macros are NSEC, USEC (for microseconds), MSEC, SEC, MINUTE, HOUR, DAY, and WEEK.
You may also use the plural of any of these.

### Scheduling Delayed Reactions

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

When this reactor receives an input `x`, it calls `schedule()`, specifying the action `a` to be triggered, the logical time offset (200 msec), and no payload. The action `a` will be triggered at a logical time 200 milliseconds after the arrival of input `x`. This will trigger the second reaction, which will use the `get_elapsed_logical_time()` function to determine how much logical time has elapsed since the start of execution.

### Zero-Delay Actions

If the specified delay in a `schedule()` call is zero, then the action `a` will be triggered one **microstep** later in **superdense time** (see [Superdense Time](language-specification#superdense-time)). Hence, if the input `x` arrives at metric logical time *t*, and you call `schedule()` as follows:

    schedule(a, 0, NULL);

then when a reaction to `a` is triggered, the input `x` will be absent (it was present at the *previous* microstep). The reaction to `x` and the reaction to `a` occur at the same metric time *t*, but separated by one microstep, so these two reactions are *not* logically simultaneous.

The metric time is visible to the C programmer and can be obtained in a reaction using either
`get_elapsed_logical_time()`, as above, or `get_logical_time()`. The latter function also returns a `long long` (aka `instant_t`, a type defined in `reactor.h`), but its meaning is now the time elapsed since January 1, 1970 in nanoseconds.

### Actions With Payloads

If an action is declared with data type, then it can carry a **payload**, a data value that becomes available to any reaction triggered by the action. This is rather tricky to use, however, because they payload must be carried in dynamically allocated memory. It will not work for payload to refer to a state variable of the reactor because that state variable will likely have changed value by the time the reactions to the action are invoked. Hence, to send a payload on an action, the C programmer must copy the data to be sent into memory that is allocated using the special function `lf_malloc()`, a Lingua-Franca-specific version of `malloc()`. The following example implements a logical delay using an action with a payload:

    reactor DelayInt(delay:time(100 msec)) {
        input in:int;
        output out:int;
        action d:{=int*=};
        reaction(in) -> d {=
            int* payload = lf_malloc(sizeof(int));
            *payload = in;
            schedule(d, self->delay, payload);
        =}
        reaction(d) -> out {=
            set(out, *((int*)d->payload));
        =}
    }

The action `d` is specified with a type `int*` (the type of an action will always have to be a pointer).
The reaction to the input `in` declares that it schedules action `d`.
On the first line of the reaction, it uses `lf_malloc` to allocate memory.
On the second line, it copies the input `in` into the allocated memory.
On the third line, it schedules the action

FIXME

## Implementation Details

### Included Libraries

The generated code includes the following standard C libraries, so there is no need for a reactor definition to explicitly include them if they are needed:

* stdio.h
* stdlib.h
* string.h
* time.h
* errno.h

In addition, the multithreaded implementation uses

* pthread.h

### Single Threaded Implementation

The runtime library for the single-threaded implementation is in the following files:

* reactor.c
* reactor_common.c (included in the above using #include)
* pqueue.c

Two header files provide the interfaces:

* reactor.h
* pqueue.h

The strategy is to have two queues of pending accessor invocations, one that is sorted by timestamp (the event queue) and one that is sorted by priority (the reaction queue). Execution proceeds as follows:

1. At initialization, an event for each timer is put on the event queue and logical time is initialized to the current time, represented as the number of nanoseconds elapsed since January 1, 1970.

2. At each logical time, pull all events from event queue that have the same earliest time stamp, find the reactions that these events trigger, and put them on the reaction queue. If there are no events on the event queue, then exit the program (unless the `-keepalive` command-line argument is given).

3. Wait until physical time matches or exceeds that earliest timestamp (unless the `-fast` command-line argument is given). Then advance logical time to match that earliest timestamp.

4.  Execute reactions in order of priority from the reaction queue.  These reactions may produce outputs, which results in more events getting put on the reaction queue.  Those reactions are assured of having lower priority than the reaction that is executing. If a reaction calls `schedule()`, an event will be put on the event queue, not the reaction queue.

5. When the reaction queue is empty, go to 2.

### Multithreaded Implementation

The runtime library for the multithreaded implementation is in the following files:

* reactor_threaded.c
* reactor_common.c (included in the above using #include)
* pqueue.c

The same two header files provide the interfaces:

* reactor.h
* pqueue.h

The default number of worker threads is given by the `threads` argument in the [target](#The-C-Target) statement.
This can be overridden with the `-threads` [command-line argument](#command-line-arguments).

Upon initialization, the main thread will create the specified number of worker threads.
A good choice is for this number to match the number of available cores.
Execution proceeds in a manner similar to the [single threaded implementation](single-threaded-implementation)
except that the worker threads concurrently draw reactions from the reaction queue.
The execution algorithm ensures that no reaction executes until all reactions that it depends on that are also
on the reaction queue have executed at the current logical time.

FIXME: Describe the algorithm exploiting parallelism.