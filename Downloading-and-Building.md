# Downloading and Building

For **users** who do not intend to contribute to the development of Lingua Franca itself, there are three options:

- An Eclipse-based [integrated development environment](#the-lingua-franca-ide) (IDE) (**not yet available as standalone product**).
- A [command-line compiler](#command-line-tools) that only requires Java (**not yet available as standalone product**).
- Source code released under a BSD license.

For **developers** of Lingua Franca, we recommend setting up Eclipse:

- See [[Developer Eclipse setup with Oomph]]

**See also:**
- [[Diagrams]]
- [[Regression Tests]]
- [[Legacy Eclipse Instructions]]
- [[Web Based Editor]]
- [[Using Maven]]

## Prerequisites

- Java, at least version 1.8.

We have tested the installation on some versions of Linux, Mac, and Windows. Please let us know if you encounter problems so that we can update this document.

If you are a Mac user running macOS Catalina, you need JDK 14 (or above) to launch the Lingua Franca IDE. More information about JDK 14 and Catalina's hardened runtime can be found [here](https://www.oracle.com/technetwork/java/javase/using-jdk-jre-macos-catalina-5781620.html).

## The Lingua Franca IDE

**FIXME:** Watch this space for instructions on downloading and running the IDE. For now, you must use the [developer setup](Developer-Eclipse-setup-with-Oomph).

## Command-Line Tools

**FIXME:** Watch this space for instructions on downloading and running the command-line tools. For now, you can [clone the repository](#Clone-the-Repository). You can then [run the command-line tools](#command-line-tools), which build themselves. Alternatively, you can use the [developer setup](Developer-Eclipse-setup-with-Oomph).

## Clone the Repository

The preferred way to work with Lingua Franca today is to use the [developer setup](Developer-Eclipse-setup-with-Oomph). If you do not wish to use Eclipse, you can instead clone the git repository. This will enable you to get updates by simply pulling the latest version of the repo.

For some reason, Eclipse wants the repository to be in a directory called `git` in your home directory. We strongly recommend cloning the repository there. Otherwise, you will end up with two copies of the repository and will likely get confused about which one you are using. Make that directory if you don't already have it:

```
 cd ~
 mkdir git
```

Sadly, there two ways to clone a repo, using https or ssh, and many people are dogmatic about which they use. Using https:

```
cd ~/git
git clone --recursive https://github.com/icyphy/lingua-franca.git
```

Or, using ssh (requires [setting up your github account](https://help.github.com/en/articles/connecting-to-github-with-ssh)):

```
git clone --recursive git@github.com:icyphy/lingua-franca.git
```

These will create a directory `lingua-franca` containing a copy of the repository. 

The `--recursive` argument ensures that  [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) are also cloned. See [[Creating and Managing Submodules]] for more details. If you omit the `--recursive` argument, then some features, including the C++ and TypeScript targets, will not work. If you previously cloned the lingua-franca repository without `--recursive` or you need to update the repository with changes in the submodules, run from inside the lingua-franca repository:

```
git pull
git submodule update --init --recursive
```

For convenience, on the rest of this page, we assume that you have set an environment variable `LF` equal to the location of this `lingua-franca` repository. For example, you can do this in a bash shell as follows:

```
cd lingua-franca
export LF=$(pwd)
```

For me, I can check this using

```
echo $LF
```

which returns

```
/Users/eal/git/lingua-franca
```

## Command-Line Tools

The repository you have cloned has a bin directory $LF/bin. This contains the following files:
* `build-lfc`: Script to build the compiler.
* `lfc`: A command-line compiler.
* `run-lf-tests`: A command to run all the Lingua Franca tests (see [[Regression Tests]]).

**It is recommended to add `$LF/bin` to the `PATH` environment variable.**
On the rest of this page, we assume that `$LF/bin` is on the `PATH`.


### `build-lfc`
Running `build-lfc` will build the Lingua Franca compiler using Gradle. The command-line options are:
```
    -c | --clean:          Build entirely from scratch.
    -h | --help:           Display this information.
    -o | --offline:        Use cached libraries.
    -s | --stacktrace:     Provide stacktrace of build errors.
```
The first time you run this, you will need a network connection because a certain amount of infrastructure gets downloaded. After that, you can specify the `--offline` option to build using local files only.

### `lfc`

You can then invoke the compiler on a Lingua Franca file as follows:
```
    lfc filename.lf
```
This will generate subdirectories `src-gen` and `bin` containing the generated and compiled code, respectively.  You can give a `-r` or `--rebuild` option to `lfc`, in which case it will rebuild the compiler (using the offline mode) before invoking it.

```
    Usage: lfc [options] file... [target-options]
    Options:
      -c | --target-compiler  Target compiler to invoke.
      -h | --help             Display this information.
      -n | --no-compile       Do not invoke target compiler.
      -r | --rebuild          Rebuild the compiler first.
```

To use the compiler, first create a directory in which you would like to work and create a file in that directory called `HelloWorld.lf` containing the following:
```
  target C;
  main reactor HelloWorld {
      timer t;
      reaction(t) {=
          printf("Hello World.\n");
      =}
  }
```
Then, in that directory, invoke the compiler:
```
    lfc HelloWorld.lf
```
This will create two directories inside your working directory, `src-gen` and `bin`. The first contains the generated C code and the second contains the resulting executable program. Run the program:
```
    bin/HelloWorld
```
This should produce output that looks something like this:
```
Start execution at time Sun Oct  6 08:42:49 2019
plus 314266000 nanoseconds.
Hello World.
Elapsed logical time (in nsec): 0
Elapsed physical time (in nsec): 1106000
```



