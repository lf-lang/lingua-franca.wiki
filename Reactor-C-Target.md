The reactor C target combines a small runtime library with a C target language.

## Goals

A key goal of this target is to make it clear what is the minimum required to realize this model of computation.
For example, it looks like dynamic memory management (malloc/free) can be entirely avoided for some models,
and that we may be able to statically validate the conditions for such models.
This could be a very valuable property for certifiable, safety-critical software.

This project will also clarify what is needed from an underlying OS.
In particular, it demonstrates that threads are not needed, and it clarifies exactly what timing services are needed.
It will also quantify what level of effort is required to realize a target from scratch.

So far, we have spent:
* Three people (Chris Gill, Edward Lee, and Marten Lohstroh) over two days (4/25-26/19).

