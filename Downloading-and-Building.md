# Downloading and Building

The Lingua Franca compiler will be made available in the following forms:

- An Eclipse-based integrated development environment (IDE).
- A command-line compiler that only requires Java.
- Source code released under a BSD license.

Only the third of these is mature at this time. A preliminary [[Diagrams]] capability provides graphical visualizations of Lingua Franca programs.

## Prerequisites

- Java, at least version 1.8.

We have tested the installation on some versions of Linux, Mac, and Windows. Please let us know if you encounter problems so that we can update this document.

If you are a Mac user running macOS Catalina, you need JDK 14 (or above) to launch the Lingua Franca IDE. More information about JDK 14 and Catalina's hardened runtime can be found [here](https://www.oracle.com/technetwork/java/javase/using-jdk-jre-macos-catalina-5781620.html).

## Download the Integrated Development Environment

FIXME: Watch this space for instructions on downloading and running the IDE. For now, you must [clone the repository](#Clone-the-Repository) and [build the IDE from source code](#building-the-ide).

## Download the Command-Line Tools Only

FIXME: Watch this space for instructions on downloading and running the command-line tools. For now, you must  [clone the repository](#Clone-the-Repository). You can then [run the command-line tools](#command-line-tools), which build themselves.

## Clone the Lingua Franca Repository

The preferred way to work with Lingua Franca is to clone the git repository and build the tools. This will ensure that you can get updates by simply pulling the latest version of the repo.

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
* `run-lf-tests`: A command to run all the Lingua Franca tests.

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
### `run-lf-tests`
To run the regression tests for the C target, do this:
```
    run-lf-tests C
```
This will (re)build the compiler (with the --offline flag enabled) and run the C target tests.
The argument `C` specifies to run all the tests for the C target. You can alternatively specify `Cpp` to run the C++ tests or `TS` to run the TypeScript tests.
The final line should look something like this:
```
    Number of tests passed: (66/66)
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

## Building the IDE

The source code can be [compiled using Gradle](#Compiling-and-Running-Tests-Using-Gradle) or [Maven](#Compiling-and-Running-Tests-Using-Maven), but the preferred method is to use Eclipse. **Be forewarned:** Eclipse is an incredibly complicated system with a fair amount of brittleness. But the capabilities it provides are extensive, so it is worth the startup effort and learning curve.

### Eclipse Instructions

These instructions will set you up as an Eclipse-based developer of the Lingua Franca IDE and compiler, which is based on [xtext](https://www.eclipse.org/Xtext/documentation/index.html).

#### 1. Installation of Eclipse and Xtext

- [Install Eclipse](https://www.eclipse.org/downloads/)
- Start Eclipse in a new workspace (a *new* workspace is safest because Eclipse is brittle).
- Install Xtext in that workspace by following [these instructions](https://www.eclipse.org/Xtext/download.html).
- Install Kieler, which is used to render diagrams of reactor programs. Instructions are [here](https://github.com/icyphy/lingua-franca/wiki/diagrams#enabling-diagram-synthesis).

#### 2. Set up the Project

- In Eclipse, select File->Import->Team->Team Project Set
- Browse to `~/git/lingua-franca/xtext` (`$LF/xtext`) and select the file `LinguaFrancaProjectSetHTTPS.psf` (if you cloned using https) or `LinguaFrancaProjectSetSSH.psf` (if you cloned using ssh).  Note that even if the .psf files are located elsewhere, the .psf files create projects that refer to files in `~/git/lingua-franca/`.  If you accidentally cloned the `lingua-franca` repo anywhere other than in `~/git/`, then you could be confused about which files Eclipse is using.
- Close the Eclipse welcome page (which obscures the projects)
- You should have six projects (and a lot of build errors). Open the `org.icyphy.linguafranca` project.

#### 3. Build the Lingua Franca IDE

- In the Package Explorer, browse to src->org.icyphy->LinguaFranca.xtext
- Right click on that file and select Run As->Generate Xtext Artifacts. It will warn you that there are errors. Proceed.
- The project will rebuild, which may take some time. Hopefully, there are no build errors.

#### 4. Run the Lingua Franca IDE

To run the Lingua Franca IDE, right click on the first project in the PackageExplorer, org.icyphy.linguafranca, and select Run As->Eclipse Application. A new Eclipse opens.  This Eclipse is the Lingua Franca IDE. In this new Eclipse:
- Select File->New->Project  (a General Project is adequate).
- Give the project a name, like "test".
- **Uncheck Use default location** and specify a location that you can remember, such as `/Users/yourname/test`. The default is ridiculous.
- Close the Eclipse welcome window, if it is open. It obscures the project.
- Right click on the project name and select New->File.
- Give the new a name like "HelloWorld.lf" (with .lf extension).
- **IMPORTANT:** A dialog appears: Do you want to convert 'test' to an Xtext Project? Say YES.
- Start typing in Lingua-Franca! Try this:
```
  target C;
  main reactor HelloWorld {
      timer t;
      reaction(t) {=
          printf("Hello World.\n");
      =}
  }
```
When you save, generated code goes into your project directory, e.g. `/Users/yourname/test`.  That directory now has two directories inside it, `src-gen` and `bin`. The first contains the generated C code and the second contains the resulting executable program. Run the program:
```
    cd /Users/yourname/test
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
  This should print "Hello World".

#### 5. Running and Editing the C Target Tests in Eclipse

The built-in regression tests provide many small, simple examples of LF programs. Browsing them can be useful to learn the capabilities, so we strongly recommend creating a project for this.

- In the new Eclipse, select File->New->Project  (a General Project is adequate)
- Give the project a name, e.g. `CTests`.
- Unselect "Use default location"
- Navigate to the test directory, e.g. for the C target, `$LF/xtext/org.icyphy.linguafranca/src/test/C`
- Open any one of the `.lf` files.
- **IMPORTANT:** A dialog appears: Do you want to convert 'test' to an Xtext Project? Say YES.

This will create two directories called `src-gen` and `bin` in the `$LF/xtext/org.icyphy.linguafranca/src/test/C` directory. Eclipse populates these directories with generated and compiled code. You can run the programs in the `bin` directory.

To browse and run the Accessors Target tests, see the [Accessors Target documentation](accessors-target).

#### Running the C Target Tests in Eclipse

The suite of regression tests can be run from within Eclipse (**the initial Eclipse that has the org.icyphy.linguafranca project**) as follows: 
- Use the Navigate->Open Type menu command and type in `LinguaFrancaGeneratorTest` and then Open.
- **FIXME: The following should not be necessary:** Click anywhere in the body of the `checkCTestModels()` method in that file.
- Right click and select Run As->JUnit Test. 
- This will run all the regression tests in the `$LF/xtext/org.icyphy.linguafranca/src/test/` directory.

#### Working on the Lingua-Franca Compiler

The source code for the compiler is in the package `org.icyphy.linguafranca`.

- The grammar is in `src/org.icyphy/LinguaFranca.xtext`
- The code generator for the C target is in `src/org.icyphy.generator/CGenerator.xtend`
- The code generator for the TypeScript target is in `src/org.icyphy.generator/TypeScriptGenerator.xtend`
- The code generator for the C++ target is in `src/org.icyphy.generator/CppGenerator.xtend`
- To add a code generator for a new target, edit `src/org.icyphy.generator/CppGenerator.xtend`

#### Troubleshooting

Eclipse is astonishingly brittle and the setup is rather complex. Many things can go wrong. Here are some hints for getting things working:

- If you did not clone the repo into the recommended directory, then importing the Team Project Set from `LinguaFrancaProjectSetHTTPS.psf` will result in Eclipse cloning a fresh copy of the lingua-franca repository; the clone will be located in `~/git/lingua-franca` (it will not use the clone that you obtained the `LinguaFrancaProjectSet.psf` from!). Note that, if you already have a clone in `~/git/lingua-franca`, that will simply be reused (not overwritten).

- Use `git status` to check for modified files and untracked files. Particularly suspicious are files with names like `.classpath` and `.project`. It is mysterious how these get modified, but we recommend trying `git stash` and removing all untracked files that you did not create yourself.  Alternatively, you can start with a fresh clone of the repo.

- You may have files in `src-gen` directories that are interfering with the build processes. For example, if you run `npm` to install Node.js modules, you will likely get many files that the build system will then try to compile. In theory, you should be able to remove all src-gen directories and then start again by generating the Xtext artifacts, as recommended above.

## More Tools

### Web-Based Editor

To create a web-based Lingua-Franca editor,

```
cd $LF/xtext
./gradlew jettyRun
```

If you then point your browser to http://localhost:8080, you should get a web-based editor. The above command will exit and shut down the web server when you hit return, so be sure to point your browser to localhost:8080 before typing return.

FIXME: What can I do with the web-based Lingua-Franca editor?  If I paste in the Minimal example from above, what happens?

### Compiling and Running Tests Using Gradle

See [`.travis.yml`](https://github.com/icyphy/lingua-franca/blob/master/.travis.yml) file for the latest commands to run the tests using Gradle.

### Compiling and Running Tests Using Maven

The following uses Maven (a build system for Java-based projects) to compile LF and run the regression tests:

```
cd $LF/xtext
mvn compile
mvn verify
```

This is impressively slow, however. To run the tests a bit faster, you can do this:

```
mvn -T 1C -o test -pl :org.icyphy.linguafranca.tests -am
```

To run the tests in just one file:

```
mvn -Dtest=LinguaFrancaGeneratorTest test
```

For more details, see [[Maven Notes]].