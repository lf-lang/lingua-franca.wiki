# Syntax

The syntax of Lingua Franca is still in flux. Since LF is a very small language, it seems tenable to document it on this wiki. To make a syntax proposal, please create a ticket for it to start a discussion. Soon as the discussion has been resolved and the ticket is closed, describe the syntax below.

The following syntax elements have been reached consensus over. 

## Keywords
- `reactor`
  - denotes a [reactor def](#reactor-def)
- `input`
  - denotes an [input decl](#input-decl)
- `output`
  - denotes an [output decl](#output-decl)
- `action`
  - denotes an [action decl](#action-decl)
- `clock`
  - denotes a [periodic action](#clock-decl)
- `reaction`
  - denotes a [reaction def](#reaction-def)

## Reactor Def

## Input Decl

## Output Decl

## Action Decl

## Clock Declaration

`clock *name*(p,t,n)`: Denotes a periodic action with the given name. The declaration can have zero to three parameters.
If zero parameters are given, then the clock will trigger exactly once at the logical start time of the execution. If the first parameter *p* is given, then it specifies the period with which the clock will be triggered in whatever units the target language uses for advancement of time. If the second parameter *t* is given, then this specifies the offset from the logical start time of the execution at which the clock will begin executing. If the third argument *n* is given, then it specifies the number of times that the clock action will fire. This argument is required to be a positive integer, whereas *p* and *t* are numbers matching whatever data type the target language uses for time.

