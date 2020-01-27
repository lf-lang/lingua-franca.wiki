# Downloading and Building

The Lingua Franca compiler will be made available in the following forms:

- An Eclipse-based integrated development environment (IDE).
- A command-line compiler that only requires Java.
- Source code released under a BSD license.

Only the third of these is mature at this time. A preliminary [[Diagrams]] capability provides graphical visualizations of Lingua Franca programs.

## Download the Integrated Development Environment

FIXME: Watch this space for instructions on downloading and running the IDE. For now, you must [clone the repository](#Clone-the-Repository) and [build the IDE from source code](#building-the-ide).

## Download the Command-Line Tools Only

FIXME: Watch this space for instructions on downloading and running the command-line tools. For now, you must  [clone the repository](#Clone-the-Repository). You can then [run the command-line tools](#command-line-tools), which build themselves.

## Clone the Lingua Franca Repository

The preferred way to work with Lingua Franca is to clone the git repository and build the tools. This will ensure that you can get updates by simply pulling the latest version of the repo.

_If you intend to use the TypeScript target, be sure to read the slightly different instructions for setting up your repository at [Clone the reactor-ts Submodule](#Clone-the-reactor-ts-Submodule)._

For some reason, Eclipse wants the repository to be in a directory called `git` in your home directory. We strongly recommend cloning the repository there. Otherwise, you will end up with two copies of the repository and will likely get confused about which one you are using. Make that directory if you don't already have it:

```
 cd ~
 mkdir git
```

Sadly, there two ways to clone a repo, using https or ssh, and many people are dogmatic about which they use. Using https:

```
cd ~/git
git clone https://github.com/icyphy/lingua-franca.git
```

Or, using ssh (requires [setting up your github account](https://help.github.com/en/articles/connecting-to-github-with-ssh)):

```
git clone git@github.com:icyphy/lingua-franca.git
```

These will create a directory `lingua-franca` containing a copy of the repository. For convenience, on the rest of this page, we assume that you have set an environment variable `LF` equal to the location of this `lingua-franca` repository. For example, you can do this in a bash shell as follows:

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

## Clone the reactor-ts Submodule

Lingua Franca uses libraries from the [reactor-ts repository](https://github.com/icyphy/reactor-ts) to generate code for the TypeScript target. These libraries are included in the Lingua Franca repository as a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules), a pointer to a particular commit in another repository. Git submodules are _not_ automatically loaded by the usual `git clone` or `git pull` commands. To get the libraries for the TypeScript target, follow these instructions.

### Cloning Fresh with reactor-ts
The easiest way to get the reactor-ts libraries is to clone them with the rest of the lingua-franca repository. Add the argument `--recursive` to your http or ssh clone command from [Clone the Lingua Franca Repository](#Clone-the-lingua-franca-repository). For example using http:

```
git clone --recursive https://github.com/icyphy/lingua-franca.git
```

### Adding reactor-ts to an Existing Lingua Franca Repository
If you already cloned the lingua-franca repository and don't have the reactor-ts submodule, run from inside the lingua-franca repository:

```
git submodule update --init --recursive
```

This will clone reactor-ts into your existing repository. Note. The --recursive flag protects you in the event of nested submodules being added to reactor-ts in the future, but at the time of this writing the flag can be safely ignored.

### Pulling Changes to the reactor-ts Submodule
Once you have cloned reactor-ts using one of the previous commands, unfortunately you must also use a special command to pull changes in the submodule. Recall that a submodule is really a pointer to a commit in another repository. If the reactor-ts pointer has been changed, running `git pull` from lingua franca will get the new pointer, but somewhat counter-intuitively it will not _update_ the contents of the submodule. To both pull the changes to the pointer and update your submodule directory with those changes run:

```
git pull
git submodule update --init --recursive
```

Note. The --init flag and --recursive flag respectively protect you from new submodules being added to the lingua-franca project and nested submodules being added into reactor-ts.

### Updating lingua-franca with changes to reactor-ts

The instructions above for pulling changes assumed Lingua Franca's pointer to a commit in reactor-ts had already been updated. So how do you update that pointer? Assuming you want the latest changes from the main branch of reactor-ts run: 

```
cd xtext/org.icyphy.linguafranca/src/lib/TS/reactor-ts
git pull origin master
cd ..
git commit reactor-ts/
git push
```

You can change up the `git pull <remote> <branch>` command as desired, but notably `git pull` without an explicit remote and branch won't work.

## Command-Line Tools

The repository you have cloned has a bin directory $LF/bin. This contains the following files:
* `lfc`: A command-line compiler.
* `run-lf-tests`: A command to run all the Lingua Franca tests.

Running either of these will build the Lingua Franca compiler using maven. To run the regression tests for the C target, do this:
```
    cd $LF
    bin/run-lf-tests C
```
This will build the compiler and run the tests. The final line should look something like this:
```
    Number of tests passed: (34/34)
```

If you are using a version of Java more recent than version 8, you will likely get warnings like this:
```
    WARNING: An illegal reflective access operation has occurred
```
These are harmless (for now). XText, on which the compiler is built, extensively uses Java reflection features that have since been deprecated.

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
    $LF/bin/lfc HelloWorld.lf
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

#### 2. Set up the Project

- In Eclipse, select File->Import->Team->Team Project Set
- Browse to `lingua-franca/xtext` (`$LF/xtext`) and select the file `LinguaFrancaProjectSetHTTPS.psf` (if you cloned using https) or `LinguaFrancaProjectSetSSH.psf` (if you cloned using ssh).
- Close the Eclipse welcome page (which obscures the projects)
- You should have five projects (and a lot of build errors). Open the `org.icyphy.linguafranca` project.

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
- The code generator for the Accessor target is in `src/org.icyphy.generator/AccessorGenerator.xtend`
- To add a code generator for a new target, edit `src/org.icyphy.generator/LinguaFrancaGenerator.xtend`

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

FIXME: Watch this space for instructions.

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