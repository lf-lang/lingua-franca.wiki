The **target** keyword specifies a runtime system and a target language.
Code given between `{= ... =}` delimiters is in the target language.
Normally, the runtime system is realized in the same language, though this is not required to be the case.
The following targets are under development:

* [C target](C-Reactor-Target): A highly portable code generator and runtime producing pure C code with minimal dependencies.
* [Accessors](accessor-reactor-target): Accessor JavaScript target.
* wirewrap-flow

Targets being contemplated include:
* Python
* Java
* RUST