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

## The TypeScript Target Specification

FIXME

## Command-Line Arguments

FIXME

## Imports

FIXME

## Preamble

FIXME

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
