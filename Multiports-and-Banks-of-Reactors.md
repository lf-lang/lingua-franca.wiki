This page describes a preliminary extension of the Lingua Franca language to support more scalable programs by providing a compact syntax for ports that can send or receive over multiple channels (tentatively called **multiports**) and multiple instances of a reactor class (tentatively called a **bank of reactors**). The examples given below include syntax of the C target for accessing the ports. Other targets will likely use different syntax with target code, delimited by `{= ... =}`, but will use the same syntax outside those delimitters.

# Multiports

To declare an input or output port to be a **multiport**, use the following syntax:

> **input**[*width*] *name*:*type*;
> **output**[*width*] *name*:*type*;

where *width* is an positive integer constant, a parameter name, or a list of integer constants and parameter names separated by `||`. For example, (see [MultiportToMultiport](https://github.com/icyphy/lingua-franca/blob/master/test/C/MultiportToMultiport.lf)):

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

**NOTE**: In `Destination`, the reaction is triggered by `in`, not by some individual channel of the multiport input. Hence, it is important when using multiport inputs to test for presence of the input on each channel, as done above with the syntax `if (in[i]->is_present) ...`. An event on any one of the channels is sufficient to trigger the reaction.

## Sending and Receiving Via a Multiport

The source reactor specifies `out` as an effect of its reaction using the syntax `-> out`. This brings into scope of the reaction body a way to access the width of the port and a way to write to each channel of the port. It is also possible to test whether a previous reaction has set an output value and to read what that value is. The exact syntax for this depends on the target language. In the C target, the width is accessed with the variable `out_width`, and `out[i]` references the output channel to write to using the `SET` macro, as shown above. In addition, `out[i]->is_present` and `out[i]->value` are defined. For example, if we modify the above reaction as follows:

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
Assume that the `Source` and `Destination` reactors above both use a parameter `width` to specify the width of their ports. Then the following connection is valid  (see [MultiportToMultiport2](https://github.com/icyphy/lingua-franca/blob/master/test/C/MultiportToMultiport2.lf))
```
main reactor MultiportToMultiport2 {
    a1 = new Source(width = 3);
    a2 = new Source(width = 2);
    b = new Destination(width = 5);
    a1.out || a2.out -> b.in;
}
```
The operator `||` denotes parallel composition. The first three ports of `b` will received input from `a1`, and the last three ports will receive input from `a2`.  Parallel composition can appear on either side of a connection. For example:
```
    a1.out || a2.out -> b1.out || b2.out || b3.out;
```
If the total width on the left does not match the total width on the right, then a warning is issued. If the left side is wider than the right, then output data will be discarded. If the right side is wider than the left, then inputs channels will be absent.

Any given port can appear only once on the right side of the `->` connection operator, so all connections to a multiport destination must be made in one single connection statement.

# Banks of Reactors

Using a similar notation, it is possible to create a bank of reactors. For example, we can can create a bank of four instances of `Source` and four instances of `Destination` and connect them as follows (see [MultiportToBankMultiport](https://github.com/icyphy/lingua-franca/blob/master/test/C/MultiportToBankMultiport.lf)):

```
main reactor BankToBankMultiport { 
	a = new[4] Source();
	b = new[4] Destination();
	a.out -> b.in;
}
```

If the `Source` and `Destination` reactors have multiport inputs and outputs, as in the examples above, then a warning will be issued if the total width on the left does not match the total width on the right. For example, the following is balanced:

```
main reactor BankToBankMultiport { 
	a = new[3] Source(width = 4);
	b = new[4] Destination(width = 3);
	a.out -> b.in;
}
```

There will be three instances of `Source`, each with an output of width 4, and fource instances of `Destination`, each with an input of width 3, for a total of 12 connections.

To distinguish the instances in a bank of reactors, the reactor may define a parameter called `bank_position` of type `int`. This will be assigned a number between 0 and *n*-1, where *n* is the number of reactor instances in the bank. For example, the following source reactor increments the output it produces by the value of `bank_position` on each reaction to the timer (see [BankToBank](https://github.com/icyphy/lingua-franca/blob/master/test/C/BankToBank.lf)):

```
reactor Source(bank_position:int(0)) {
	timer t(0, 200 msec);
	output out:int;
	state s:int(0);
	reaction(t) -> out {=
        SET(out, self->s);
   	    self->s += self->bank_position;
	=}
}
```

The width of a bank may also be given by a parameter.

# Alternative Names

Terminology is important. Here are a few alternative names for concepts, where the first name (in bold) is the one used in the document above.

* **multiport**: multiplex port, bank of ports, port bank.
* **bank of reactors**: multireactor, reactor bank, multiplex reactor.
* **bank_position**: bank_idx, bank_index, bank_id, id, index.