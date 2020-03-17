In the TypeScript reactor target for Lingua Franca, reactions are written in TypeScript and the code generator generates a standalone TypeScript program that can be compiled to JavaScript and run on Node.js.

FIXME

## A Minimal Example

A "hello world" reactor for the TypeScript target looks like this:

```
target TypeScript;
main reactor Minimal {
    timer t;
    reaction(t) {=
        console.log("Hello World.");
    =}
}
```

FIXME

## The TypeScript Target Specification


To have Lingua Franca generate TypeScript code, start your `.lf` file with the following target specification:

    target TypeScript;

A TypeScript target specification may optionally include the following parameters:

* ```fast [true|false]```: Whether to execute as fast as possible ignoring real time. This defaults to false.
* ```keepalive [true|false]```: Whether to continue executing even when there are no events on the event queue. The default is false. Usually, you will want to set this to true when you have **physical action**s.
* ```logging [ERROR|WARN|INFO|LOG|DEBUG]```: The level of diagnostic messages about execution to print to the console. A message will print if this parameter is greater than or equal to the level of the message (`ERROR` < `WARN` < `INFO` < `LOG` < `DEBUG`). Internally this is handled by the [ulog module](https://www.npmjs.com/package/ulog). 
* ```timeout <n> <units>```: The amount of logical time to run before exiting. By default, the program will run forever or until forcibly stopped, with control-C, for example.

For example, for the TypeScript target, in a source file named Foo.lf, you might specify:

    target TypeScript {
        fast: true,
        timeout: 10 secs,
        logging: INFO,

    };

The `fast` option given above specifies to execute the file as fast as possible, ignoring timing delays.

The `logging` option indicates diagnostic messages tagged as `ERROR`, `WARN`, and `INFO` should print to the console. Messages tagged `LOG` or `DEBUG` will not print.

The `timeout` option specifies to stop after 10 seconds of logical time have elapsed.

FIXME: let these options be overriden by command-line options.

FIXME

## Command-Line Arguments

FIXME

## Imports

The [import statement](Language-Specification#import-statement) can be used to share reactor definitions across several applications. Suppose for example that we modify the above Minimal.lf program as follows and store this in a file called HelloWorld.lf:

```
target TypeScript;
reactor HelloWorldInside {
    timer t;
    reaction(t) {=
        console.log("Hello World.");
    =}
}
main reactor HelloWorld {
    a = new HelloWorldInside();
}
```

This can be compiled and run, and its behavior will be identical to the version above.
But now, this can be imported into another reactor definition as follows:

```
target TypeScript;
import HelloWorld.lf;
main reactor TwoHelloWorlds {
    a = new HelloWorldInside();
    b = new HelloWorldInside();
}
```

This will create two instances of the HelloWorld reactor, and when executed, will print "Hello World" twice.

A more interesting illustration of imports can be found in the Import.lf test case in the [test directory](https://github.com/icyphy/lingua-franca/tree/master/xtext/org.icyphy.linguafranca/src/test/TS).

## Preamble

Reactions may contain arbitrary TypeScript code, but often it is convenient for that code to invoke node modules or to share function/type definitions.  For either purpose, a reactor may include a **preamble** section. For example, the following reactor uses Node's built in path module to extract the base name from a path:

```
target TypeScript;
main reactor Preamble {
    preamble {=
        import * as path from 'path';
    =}
    reaction (startup) {=
        var filename = path.basename('/Users/Refsnes/demo_path.js');
        console.log(filename);
    =}
}
```

This will print:

```
demo_path.js
```

By putting the `import` in the **preamble**, the library becomes available in all reactions of this reactor. Oddly, it also becomes available in all subsequently defined reactors in the same file or in files that include this file.

You can also use the preamble to define functions that are shared across reactions and reactors:

```
main reactor Preamble {
    preamble {=
        function add42( i:number) {
            return i + 42;
        }
    =}
    timer t;
    reaction(t) {=
        let s = "42";
        let radix = 10;
        let i = parseInt(s, radix);
        console.log("Converted string " + s + " to number " + i);
        console.log("42 plus 42 is " + add42(42));
    =}
}
```

Not surprisingly, this will print:

```
Converted string 42 to number 42
42 plus 42 is 84
```


## Reactions

FIXME

### Inputs and Outputs

FIXME

### Using State Variables

FIXME

### Using Parameters

FIXME

### Sending and Receiving Arrays and Structs

FIXME

#### Dynamically Allocated Arrays

FIXME

#### Macros For Setting Output Values

FIXME

#### Dynamically Allocated Structs

FIXME

## Timed Behavior

FIXME

### Scheduling Delayed Reactions

FIXME

## Actions With Values

FIXME

## Stopping Execution

FIXME

## Implementation Details

### Included Libraries

FIXME

### Single Threaded Implementation

FIXME

### Multithreaded Implementation

FIXME
