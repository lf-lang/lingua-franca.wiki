
> :warning: **Important:** The Rust target is not functional yet. This is early WIP documentation to let you try it out if you're curious

In the Rust reactor target for Lingua Franca, reactions are written in Rust and the code generator generates a standalone Rust program that can be compiled and run on platforms supported by rustc. The program depends on a runtime library distributed as the crate [reactor_rt](https://github.com/icyphy/reactor-rust), and depends on the Rust standard library.

<!-- Note that C++ is not a safe language. There are many ways that a programmer can circumvent the semantics of Lingua Franca and introduce nondeterminism and illegal memory accesses. For example, it is easy for a programmer to mistakenly send a message that is a pointer to data on the stack. The destination reactors will very likely read invalid data. It is also easy to create memory leaks, where memory is allocated and never freed. Note, however, that the C++ reactor library is designed to prevent common errors and to encourage a safe modern C++ style. Here, we introduce the specifics of writing Reactor programs in C++ and present some guidelines for a style that will be safe. -->

## Setup

In order to compile the generated Rust source code, you need a recent version of [Cargo](https://doc.rust-lang.org/cargo/), the Rust package manager. See [How to Install Rust and Cargo](https://doc.rust-lang.org/cargo/getting-started/installation.html) if you don't have them on your system.

You can use a development version of the runtime library by setting the environment variable `RUST_REACTOR_RT_PATH` to the root directory of the runtime library crate sources. If LFC sees this variable set while generating code, it will ask Cargo to fetch the runtime library from there. 

For now the runtime crate is *not available on crates.io or publicly on Github*. Until then, the `RUST_REACTOR_RT_PATH` variable is the only way to use the Rust target.

## Proof of concept

From the root clone directory (replaced here by `$WD` or `$(pwd)`):

```shell
$ ./gradlew runLfc --args "$(pwd)/test/Rust/src/Minimal.lf"

> Task :org.lflang:compileJava
...
> Task :org.lflang:runLfc
Generating code for: file:$WD/test/Rust/src/Minimal.lf
******** mode: STANDALONE
******** source file: $WD/test/Rust/src/Minimal.lf
******** generated sources: $WD/test/Rust/src-gen/Minimal
Generating file Cargo.toml...
Done in 29 ms.
Generating file src/main.rs...
Done in 1 ms.
Generating file src/reactors/mod.rs...
Done in 2 ms.
Generating file src/reactors/minimal.rs...
Done in 8 ms.
--- Looking for command cargo ... SUCCESS
--- Current working directory: $WD/test/Rust/src-gen/Minimal
--- Executing command: cargo +nightly build --release --out-dir $WD/test/Rust/bin -Z unstable-options
   Compiling minimal v1.0.0 ($WD/test/Rust/src-gen/Minimal)
    Finished release [optimized] target(s) in 0.59s
SUCCESS (compiling generated Rust code)
Generated source code is in $WD/test/Rust/src-gen/Minimal
Compiled binary is in $WD/test/Rust/bin
Code generation finished.

BUILD SUCCESSFUL in 4s
6 actionable tasks: 2 executed, 4 up-to-date

$ tree test/Rust/src-gen/Minimal
test/Rust/src-gen/Minimal
├── Cargo.lock
├── Cargo.toml
├── src
│   ├── main.rs
│   └── reactors
│       ├── minimal.rs
│       └── mod.rs
└── target
    ├── ...

$ test/Rust/bin/minimal
Hello World.
```


> :warning: **Note** What follows is destined to be the real doc page in the future


## A Minimal Example

A "hello world" reactor for the C++ target looks like this:
```
target Rust;

main reactor Minimal {
    reaction(startup) {=
        println!("Hello, reactors!");
    =}
}
```

The `startup` action is a special [action](https://github.com/icyphy/lingua-franca/wiki/Language-Specification#Action-Declaration) that triggers at the start of the program execution causing the [reaction](https://github.com/icyphy/lingua-franca/wiki/Language-Specification#Reaction-Declaration) to execute. This program can be found in a file called [Minimal.lf](https://github.com/icyphy/lingua-franca/blob/master/test/Rust/src/Minimal.lf) in the [test directory](https://github.com/icyphy/lingua-franca/tree/master/test/Rust), where you can also find quite a few more interesting examples. If you compile this using the [`lfc` command-line compiler](downloading-and-building#Command-Line-Tools) or the [Eclipse-based IDE](downloading-and-building#Download-the-Integrated-Development-Environment), then generated source files will be put into a subdirectory called `src-gen/Minimal`. In addition, an executable binary will be compiled using Cargo. The resulting executable will be called `Minimial` and be put in a subdirectory called `bin`. If you are in the Rust test directory, you can execute it in a shell as follows:
```
 bin/Minimal
```

The resulting output should look something like this:
```
[INFO]  Starting the execution
Hello World!
[INFO]  Terminating the execution
```

## The Rust Target Specification

TODO