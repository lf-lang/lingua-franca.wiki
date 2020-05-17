The **target** directive in a Lingua Franca file specifies the target language, the language in which the reactions are written, as well as a number of options specifying what kind of code to generate. Designers of new targets are encouraged to follow a common specification, described here. No target specification currently follows this specification, but work is in progress to make the C, Cpp, and TS targets follow it. Exceptions are noted in the target-specific documentation.

An example target specification looks like this:

```
target C {
	compile: "gcc -O2",
	fast: true,
	federates: {
	  RTI: {host: "localhost", port: 15045},
	  X: {reactors: [a, b], host: localhost, port: 15050, timeout: 10 secs},
	  Y: {reactors: [c], host: localhost, port: 15055, threads: 1}
	},
	import: file.yml,
	keepalive: true,
        logging: DEBUG,
	threads: 4,
	timeout: 10 secs
}
```

The syntax here is a subset of (YAML)[https://en.wikipedia.org/wiki/YAML] (Yet Another Markup Language). Braces `{ ... }` denote a **map**, comma-separated key-value pairs, where the key is an identifier, and the **value** is either an **identifier**, a **string** (surrounded by quotation marks), a **number**, a **time**, a **map**, or an **array**. An array is delimited with square brackets `[ ... ]` and is a comma-separated list of values. Using the `import` directive, the fields can be specified in an external file. 

The meaning of each of these options is given below.

### compile

This option specifies the command that should be used when compiling the generated program using the target language compiler. The name of the generated program will be appended to the end of the command. The above example gives the default compile command for the C target, `gcc -O2`, which specifies to use the compiler `gcc` with a moderate level of optimization.

### fast

By default, a Lingua Franca program will not advance to the next logical time until physical time elapses to match or exceed that logical time. To prevent this slowing of execution, specify a **fast** value of true. Note that this option will likely become obsolete as Lingua Franca acquires the notion of **realtime** reactions.

### federates

A Lingua Franca program can be separated into separate programs called **federates** that communicate with one another.  This option names the federates and specifies which reactors should be mapped to which federates. There is always one federate named **RTI**, for **runtime infrastructure**, that has no reactors mapped to it. This federate coordinates startup and shutdown and may, if the implementation is centralized, mediate communication. If there are *n* federates, then the code generator will generate *n* separate programs with names of the form *Name_Federate*, where *Name* is the name of the file containing the **main reactor** (the top level reactor) and *Federate* is the name of the federate or 'RTI'.  The *n* programs must be started on each of the hosts. The RTI will specify the starting logical time for each of the federates and will delay the start of execution of all federates until all federates are ready to start. The RTI can also play the role of **auth**, an authentication and authorization server that ensures that only the generated programs can establish connections with each other and that their communciation is encrypted, as explained in the [Security](#Security) section below.

The code generator will produce code that makes no more than 2*n*<sup>2</sup> socket connections between hosts. In a centralized implementation, all communication is mediated by the RTI. In a decentralized implementation, the federates communicate with one another directly. In the latter case, a socket connection between hosts *X* and *Y* is made only if there is a reactor mapped to *X* sends messages to a reactor mapped to *Y*. The sending side is the **server** and the receiving side is the **client**. If there are messages flowing in both directions between two hosts, then two socket connections will be established, one for each direction of message flow.

In the above example, two hosts are specified with names X and Y. The host options are as follows:

* **host**: The network address of the host. This should be an IPv4 address (e.g. `"93.184.216.34"`), IPv6 address (e.g. `"2606:2800:220:1:248:1893:25c8:1946"`), or a domain name (e.g. `"www.example.com"`). It can also be `"localhost"` (the default if it is not given) or `"0.0.0.0"`.  These addresses are used in the generated code to establish socket connections between hosts for messages to traverse. The addresses can be overridden on the command line when invoking each of the generated programs. Addresses may be reused for different host names, in which case the (logical) hosts will be mapped to the same physical host.

  In the above example, `localhost` is used. This is the default if no address is specified. Using `localhost` specifies that the generated programs should establish connections only with processes running on the local machine. This is ideal for testing. If you use `0.0.0.0`, then you are also specifying that the local machine (the one performing the code generation) will be the host, but now the process(es) running on this local machine can establish connections with processes on remote machines. The code generator will determine the IP address of the local machine, and any other hosts that need to communicate with reactors on the local host will use the current IP address of that local host at the time of code generation. Note that if the machine uses DHCP to obtain its address, then the generated code may not work in the future since the address of the machine may change in the future.

* **name**: A name to assign to the federate. This must be an identifier with no spaces.

* **port**: This option specifies the *starting* port number for sockets established on this host. If there are *n* hosts, then the generated program for each host will need no more than 2*n* ports. These will be numbered sequentially starting at the specified port number. If when the generated programs begin to run a required port is not available, then the program will fail and any programs with which it communciates will time out. The port numbers cannot be dynamically reassigned because the remote programs need to know what port is being used.

* **reactors**: This option is an array of instance names for reactors in the **main reactor**. Any reactors that are not mentioned in any such array will be mapped to the first host. Hence, the default is that all reactors get mapped to the first host. When a reactor's output is connected to an input of a reactor on a different host, the generated code for each of the two hosts will include a **proxy** reactor that manages the communication. Each generated program, therefore, has a reactor for each reactor in the original source, but some of those reactors are proxies. If a host does not directly communicate with a particular proxy reactor, then the proxy will be empty and will never execute on that host. 

* **timeout**: The timeout option specifies the amount of physical time that the generated program will wait on this host to establish communication with the other hosts with which it communicates. If communication is not established by the specified time, then the program will exit with an error code. **FIXME**: Need to specify a reasonable default here.

* **threads**: This specifies the number of worker threads that the generated code should use on this particular host. If this option is not given, then the value for each host will default to the value given for the target's **threads** option (see below). Normally, this number should equal the number of cores on this machine. 

### keepalive

By default, a Lingua Franca program will terminate when there are no more events to process anywhere in the program. To prevent this, specify *true* for the value of keepalive.

**NOTE**: For a distributed program, this requires a distributed consensus to halt all programs due to lack of events.

### logging

The logging level. This regulates how verbose output to the logs is. The valid values are ERROR, WARN, INFO, LOG, and DEBUG, with ERROR being the default (least verbose).

### threads

The number of worker threads to use to execute the program. A good choice is to have this number match the number of cores on the executing machine. If this option is not given and the **hosts** option is also not given, then the generated program may not be threaded at all. It may not require any thread-related operating system services and will not require that the target platform have an implementation of a thread library.

### timeout

The **timeout** option gives the maximum amount of logical time for which the program will run. When logical time reaches the start time plus this specified amount, then all events at that logical time (including all microsteps that might occur at that logical time) are processed and then the program terminates normally.

The timeout is given a duration (an integer) and the units. The units can be any of nsec, usec, msec, sec, minute, hour, day, week, or the plurals of those.

The default timeout is 0. A timeout of 0 (zero) is interpreted as a directive to run with no timeout. The program should not terminate until one of the following occurs:

* A reaction invokes a `stop` function in the target language.

* If the `keepalive` option is false, then termination can occur when there are no more events to process.

* The program is externally killed.

## Security

In addition to generating a program for each host, the code generator generates configuration files for a program called **auth** designed to run on the first host that is preconfigured to provide authentication and authorization to each of the other generated programs together with encryption keys that are used for communicating between them. The auth program should be started first since non of the other generate programs will be able to authenticate without it.

The auth program, written by Hokeun Kim, comes from https://github.com/iotauth/iotauth and provides "locally centralized, globally distributed" authentication and authorization. Papers describing this work can be found here: [[IoTDI '17](https://dl.acm.org/citation.cfm?id=3054980)], [[FiCloud '16](http://ieeexplore.ieee.org/document/7575852/)] [[IT Professional '17'](https://ieeexplore.ieee.org/document/8057722/)].

## Protobufs

Communication between hosts can only be accomplished on channels where the message types are either language primitives or [Protobufs](Protobufs). All other datatypes will be reject at code generation time.

## Timestamps

**FIXME**: this needs work. The default specified here is probably not the right default.

By default, a message sent from one host to another will be assigned a new logical timestamp at the receiving end based on the local physical time at the receiving end. Under this default, a distributed Lingua Franca program will not have the same behavior as the same program without the **hosts** option in the target specification. To get deterministic behavior, **FIXME**: we need some syntax to specify that a communication should preserve timestamps.

For a deterministic communication channel, 

## Command Line

Many target parameters can be overridden on the command line when invoking a program. For example, suppose you have a Lingua Franca program `Foo.lf` with the above target specification and a `main reactor Foo`. Then you can override the above default `fast` as follows

```
bin/Foo --fast false
```

The convention is that each command-line option takes one argument, which appears next on the command line. Each command-line argument has a one-letter abbreviation:

```
bin/Foo -f false
```

If the argument includes spaces or commas, then it must be surrounded by quotation marks on the command line, as follows:
```
bin/Foo --timeout "1 sec"
bin/Foo -o "1 sec"
```
The convention is that each command-line option overrides defaults specified in the target specification.
