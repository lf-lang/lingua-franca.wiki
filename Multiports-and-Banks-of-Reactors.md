This page describes a preliminary extension of the Lingua Franca language to support more scalable programs by providing a compact syntax for ports that can send or receive over multiple channels (tentatively called **multiports**) and multiple instances of a reactor class (tentatively called a **bank of reactors**). The examples given below include syntax of the C target for accessing the ports. Other targets will likely use different syntax.

# Multiports

To declare an input or output port to be a **multiport**, use the following syntax:

> **input**[*width*] *name*:*type*;
> **output**[*width*] *name*:*type*;

where *width* is an positive integer constant or a parameter name. For example, (see [MultiportToMultiport](https://github.com/icyphy/lingua-franca/blob/master/test/C/MultiportToMultiport.lf)):

```
target C;
reactor Source {
    output[4] out:int;
    reaction(startup) -> out {=
        for(int i = 0; i < out_width; i++) {
            SET(out[i], i);
        }
    =}
}
reactor Destination {
    input[4] in:int;
    reaction(in) {=
        int sum = 0;
        for (int i = 0; i < in_width; i++) {
            if (in[i]->is_present) sum += in[i]->value;
        }
        printf("Sum of received: %d.\n", sum);
    =}
}
main reactor MultiportToMultiport { 
    a = new Source();
    b = new Destination();
    a.out -> b.in;
}
```

The `Source` reactor has a four-way multiport output and the `Destination` reactor has a four-way multiport input. These channels are connected all at once on one line, the second line from the last. Running this program produces:

```
Sum of received: 6.
```

## Sending and Receiving Via a Multiport

The source reactor specifies `out` as an effect of its reaction using the syntax `-> out`. This brings into scope of the reaction body a way to access the width of the port and a way to write to each channel of the port. It will also become possible to test whether a previous reaction has set an output value and to read what that value is. The exact syntax for this depends on the target language.

In the C target, the width is accessed with the variable `out_width`, and `out[i]` references the output channel to write to using the `SET` macro, as shown above. In addition, `out[i]->is_present` and `out[i]->value` are defined. For example, if we modify the above reaction as follows:

```
reactor Source {
    output[4] out:int;
    reaction(startup) -> out {=
        for(int i = 0; i < out_width; i++) {
            printf("Before SET, out[%d]->is_present has value %d\n", i, out[i]->is_present);
            SET(out[i], i);
            printf("AFTER set, out[%d]->is_present has value %d\n", i, out[i]->is_present);
            printf("AFTER set, out[%d]->value has value %d\n", i, out[i]->value);
        }
    =}
}
```

then we get the output:

```
​```
Before SET, out[0]->is_present has value 0
AFTER set, out[0]->is_present has value 1
AFTER set, out[0]->value has value 0
Before SET, out[1]->is_present has value 0
AFTER set, out[1]->is_present has value 1
AFTER set, out[1]->value has value 1
Before SET, out[2]->is_present has value 0
AFTER set, out[2]->is_present has value 1
AFTER set, out[2]->value has value 2
Before SET, out[3]->is_present has value 0
AFTER set, out[3]->is_present has value 1
AFTER set, out[3]->value has value 3
Sum of received: 6.
```

If you access `out[i]->value` before any value has been set, the result is undefined.

## Parameterized Widths
The width of a port may be given by a parameter. For example, the above `Source` reactor can be rewritten
```
reactor Source(width:int(4)) {
    output[width] out:int;
    reaction(startup) -> out {=
        for(int i = 0; i < out_width; i++) {
            SET(out[i], i);
        }
    =}
}
```
## Connecting Reactors with Different Widths
Assume that the `Source` and `Destination` reactors above both use a parameter `width` to specify the width of their ports. Then the following connection is valid:
```
main reactor MultiportToMultiport { 
    a1 = new Source(width = 2);
    a2 = new Source(width = 3);
    b = new Destination(width = 5);
    a1.out || a2.out -> b.in;
}
```
The operator `||` denotes parallel composition. The first two ports of `b` will received input from `a1`, and the last three ports will receive input from `a2`.  Parallel composition can appear on either side of a connection. For example:
```
    a1.out || a2.out -> b1.out || b2.out || b3.out;
```
The total width on the left is required to match the total width on the right.

Any given port can appear only once on the right side of the `->` connection operator, so all connections to a multiport destination must be made in one single connection statement.

# Banks of Reactors

# Connections

## Mismatched Widths

The statement

```
    a.out -> b.in;
```

above connects a multiport output to a multiport input. The meaning of such a connection is to create *n* channels between the two reactors, where *n* is the minimum of the widths of the two ports. Hence, the widths need not be identical. 



In each connection statement, make as many connections as possible until either the source ports or the destination ports have been used up.  If either is not used up, then subsequent connection statements will pick up where this one left off.  If the source connection is used up, then subsequent connection statements from this same source will start over from the beginning.

If after all connections in a reactor have been made, there remain either destination ports or source ports that have not been used up, issue a warning. Despite the warning, the generated code will run. An output channel that has no corresponding input channel simply results in discarding the data. An input channel that has no corresponding output channel will always have its `is_present` field evaluate to false.

# Alternative Names

Terminology is important. Here are a few alternative names for concepts, where the first name (in bold) is the one used in the document above.

* **multiport**: multiplex port, bank of ports, port bank.
* **bank of reactors**: multireactor, reactor bank, multiplex reactor.
* **bank_position**: bank_idx, bank_index, bank_id, id, index.