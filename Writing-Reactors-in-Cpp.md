**This is a work in progress!**
***

In the C++ reactor target for Lingua Franca, reactions are written in C++ and the code generator generates a standalone C++ program that can be compiled and run on all major platforms. Our continous integration ensures compatibility with Windows, MacOS and Linux.
The C++ target solely depends on a working C++ build system including a recent C++ compiler (supporting C++17) and [CMake](https://cmake.org/) (>= 3.5). It relies on the [reactor-cpp](https://github.com/tud-ccc/reactor-cpp) runtime, which is automatically fetched and compiled in the background by the Lingua Franca compiler.

Note that C++ is not a safe language. There are many ways that a programmer can circumvent the semantics of Lingua Franca and introduce nondeterminism and illegal memory accesses. For example, it is easy for a programmer to mistakenly send a message that is a pointer to data on the stack. The destination reactors will very likely read invalid data. It is also easy to create memory leaks, where memory is allocated and never freed. Note, however, that the C++ reactor library is designed to prevent common errors and to encourage a safe modern C++ style. Here, we introduce the specifics of writing Reactor programs in C++ and present some guidelines for a style that will be safe.

## Setup

The following tools are required in order to compile the generated C++ source code:
* A recent C++ compiler supporting C++17
* A recent version of cmake (At least 3.5)

## A Minimal Example

A "hello world" reactor for the C++ target looks like this:
```
target Cpp;

main reactor {
    reaction(startup) {=
        std::cout << "Hello World!\n";
    =}
}
```

The `startup` action is a special [action](https://github.com/icyphy/lingua-franca/wiki/Language-Specification#Action-Declaration) that triggers at the start of the program execution causing the [reaction](https://github.com/icyphy/lingua-franca/wiki/Language-Specification#Reaction-Declaration) to execute. This program can be found in a file called [Minimal.lf](https://github.com/icyphy/lingua-franca/blob/master/test/Cpp/src/Minimal.lf) in the [test directory](https://github.com/icyphy/lingua-franca/tree/master/test/Cpp), where you can also find quite a few more interesting examples. If you compile this using the [`lfc` command-line compiler](downloading-and-building#Command-Line-Tools) or the [Eclipse-based IDE](downloading-and-building#Download-the-Integrated-Development-Environment), then generated source files will be put into a subdirectory called `src-gen/Minimal`. In addition, an executable binary will be compiled using your system's C++ compiler. The resulting executable will be called `Minimial` and be put in a subdirectory called `bin`. If you are in the C++ test directory, you can execute it in a shell as follows:
```
 bin/Minimal
```

The resulting output should look something like this:
```
[INFO]  Starting the execution
Hello World!
[INFO]  Terminating the execution
```

## The C++ Target Specification

To have Lingua Franca generate C++ code, start your `.lf` file with the following target specification:

    target Cpp;

A C++ target specification may optionally include the following parameters:

* ```build-type "type"```: The *build type* to be used by the C++ compiler. This can be any of Release, Debug, RelWithDebInfo and MinSizeRel. It defaults to Release.
* ```cmake-include "file"```: An optional *file* to be included by the generated cmake build system. This gives control over the way LF programs are build and allows for instance to include and link to external libraries. (See [`AsyncCallvack.lf`](https://github.com/icyphy/lingua-franca/blob/master/xtext/org.icyphy.linguafranca/src/test/Cpp/AsyncCallback.lf) for an example)
* ```compiler "command"```: The *command* to use to compile the generated code. Normally CMake selects the best compiler for your system, but you can use this parameter to point it to your preferred compiler.
* ```external-runtime-path "path"```: When specified, the resulting binary links to a pre-compiled external runtime library located in *path*  instead of the default one.
* ```fast [true|false]```: Whether to execute as fast as possible ignoring real time. This defaults to false.
* ```keepalive [true|false]```: Whether to continue executing even when there are no events on the event queue. The default is false. Usually, you will want to set this to true when you have **physical action**s.
* ```logging [ERROR|WARN|INF|DEBUG]```: The level of diagnostic messages about execution to print to the console. A message will print if this parameter is greater than or equal to the level of the message (`ERROR` < `WARN` < `INFO` < `DEBUG`). 
* ```no-compile [true|false]```: If this is set to true, then the Lingua Franca compiler will only generate code and not run the C++ compiler. This defaults to false.
* ```no-runtime-validation [true|false]```: If this is set to true, then all runtime checks in [reactor-cpp](https://github.com/tud-ccc/reactor-cpp) will be disabled. This brings a slight performance boost but should be used with care and only on tested programs. This defaults to false.
* ```runtime-version "version"```: Specify the *version* of the runtime library the compiled binary should link against. *version* can be any tag, branch name or git hash in the [reactor-cpp](https://github.com/tud-ccc/reactor-cpp) repository.
* ```threads <n>```: The number of worker threads *n* that are used to execute reactions. This is required to be a positive integer. If this is not specified or set to zero, then the number of worker threads will be set to the number of hardware threads of the executing system. If this is set to one, the scheduler will not create any worker threads and instead inline the execution of reactions. This is an optimization and avoids any unnecessary synchronization. Note that, in contrast to the C target, the single threaded implementation is still thread safe and asynchronous reaction scheduling is supported.
* ```timeout <n> <unit>```: The amount of logical time to run before exiting. By default, the program will run forever or until forcibly stopped, with control-C, for example.

## Command-Line Arguments

The generated C++ program understands the following command-line arguments, each of which has a short form (one character) and a long form:

* `-f, --fast`:  If set, then the program will execute as fast as possible, letting logical time advance faster than physical time.
* `-o, --timeout '<duration> <units>'`: Stop execution when logical time has advanced by the specified *duration*. The units can be any of nsec, usec, msec, sec, minute, hour, day, week, or the plurals of those.
* `-k, --keepalive`: If set, then the program will keep executing until either the `timeout` logical time is reached or the program is externally killed. If you have `physical action`s, it usually makes sense to set this.
* `-t, --threads <n>`: Use n worker threads for executing reactions.
* `-h, --help`: Print the above information.

If the main reactor declares parameters, these parameters will appear as additional CLI options that can be specified when invoking the binary.

## Imports

The [import statement](Language-Specification#import-statement) can be used to share reactor definitions across several applications. Suppose for example that we modify the above Minimal.lf program as follows and store this in a file called [HelloWorld.lf](https://github.com/icyphy/lingua-franca/blob/master/test/Cpp/src/HelloWorld.lf):

    target Cpp;
    reactor HelloWorld {
        reaction(startup) {=
            std::cout << "Hello World.\n";
        =}
    }
    main reactor HelloWorldTest {
        a = new HelloWorld();
    }

This can be compiled and run, and its behavior will be identical to the version above.
But now, this can be imported into another reactor definition as follows:

    target Cpp;
    import HelloWorld.lf;
    main reactor TwoHelloWorlds {
        a = new HelloWorld();
        b = new HelloWorld();
    }

This will create two instances of the HelloWorld reactor, and when executed, will print "Hello World" twice.

Note that in the above example, the order in which the two reactions are invoked is undefined
because there is no causal relationship between them. In fact, you might see garbled output as on default multiple worker threads are used to execute the program and `std::cout` is not thread safe. You can restrict execution to one thread if you modify the target specification to say:

    target Cpp {threads: 1};

A more interesting illustration of imports can be found in the [Import.lf](https://github.com/icyphy/lingua-franca/blob/master/test/Cpp/src/Import.lf) test case.
