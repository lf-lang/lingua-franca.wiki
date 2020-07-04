On July 2, 2020, a change was pushed into the Lingua Franca repo that requires users to change their C code in reactions of reactors using the C target. Such non-backward-compatible changes are expected to be rare. Below is a summary of the changes you must make to your C code to use the new syntax. See the [Writing Reactors in C](writing-reactors-in-c) for details:

* Macros: Macros for setting outputs are now upper case rather than lower case: `SET`, `SET_ARRAY`, `SET_NEW`, `SET_NEW_ARRAY`, `SET_PRESENT`, and `SET_TOKEN`.
* Reading input values: The value of an input port is now `in->value` instead of `in`.
* Is present: Whether an input is present is indicated by `in->is_present` rather than `in_is_present`.
* Output values: When using `set_new`, `set_new_array` or anything else that directly sets or references output values, the value is referenced by `out->value` rather than `*out`.
* Action values: The value of an action named `a` is now `a->value` rather than `a`.  Similarly, use `a->has_value` rather than `a_has_value` and `a->is_present` rather than `a_is_present`.

