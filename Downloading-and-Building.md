# Downloading and Building

The Lingua Franca compiler will be made available in the following forms:

- An Eclipse-based integrated development environment (IDE).
- A command-line compiler that only requires Java.
- Source code released under a BSD license.

Only the third of these is mature at this time.

## Integrated Development Environment

FIXME: Watch this space for instructions on downloading and running the IDE. For now, you must [build the IDE from source code](#building-from-source).

## To Start: Clone the Repository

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

These will create a directory `lingua-franca` containing a copy of the repository. The compiler is in a subdirectory `xtext`. For convenience, on the rest of this page, we assume that you have set an environment variable `LF` equal to the location of this `xtext` directory. For example, you can do this in a bash shell as follows:

```
cd lingua-franca/xtext
export LF=$(pwd)
```

For me, I can check this using

```
echo $LF
```

which returns

```
/Users/eal/git/lingua-franca/xtext
```

## Command-Line Tools

The repository you have cloned has a bin directory $LF/../bin.
FIXME: Change $LF to point to the root. Have to make changes with all uses below.
FIXME: Watch this space for downloading an executable jar file that compiles Lingua Franca code. For now, you must [build the command-line tools from source code](#command-line-compiler).

## Building from Source

The preferred way to work with Lingua Franca is to clone the git repository and build the tools. This will ensure that you can get updates by simply pulling the latest version of the repo. The source code can be [compiled using Gradle](#Compiling-and-Running-Tests-Using-Gradle) or [Maven](#Compiling-and-Running-Tests-Using-Maven), but the preferred method is to use Eclipse. **Be forewarned:** Eclipse is an incredibly complicated system with a fair amount of brittleness. But the capabilities it provides are extensive, so it is worth the startup effort and learning curve.

### Eclipse Instructions

These instructions will set you up as an Eclipse-based developer of the Lingua Franca IDE and compiler, which is based on [xtext](https://www.eclipse.org/Xtext/documentation/index.html).

#### 1. Installation of Eclipse and Xtext

- [Install Eclipse](https://www.eclipse.org/downloads/)
- Start Eclipse in a new workspace (a *new* workspace is safest because Eclipse is brittle).
- Install Xtext in that workspace by following [these instructions](https://www.eclipse.org/Xtext/download.html).

#### 2. Set up the Project

- In Eclipse, select File->Import->Team->Team Project Set
- Browse to `lingua-franca/xtext` (`$LF`) and select the file `LinguaFrancaProjectSetHTTPS.psf` (if you cloned using https) or `LinguaFrancaProjectSetSSH.psf` (if you cloned using ssh).
- Close the Eclipse welcome page (which obscures the projects)
- You should have five projects (and a lot of build errors). Open the `org.icyphy.linguafranca` project.

#### 3. Build and Run the Lingua Franca IDE

- In the Package Explorer, browse to src->org.icyphy->LinguaFranca.xtext
- Right click on that file and select Run As->Generate Xtext Artifacts. It will warn you that there are errors. Proceed.
- The project will rebuild, which may take some time. Hopefully, there are no build errors.
- To run the Lingua Franca IDE, right click on the first project in the PackageExplorer, org.icyphy.linguafranca and select Run As->Eclipse Application.
- A new Eclipse opens.  This Eclipse is the Lingua Franca IDE

#### 4. Create Lingua Franca Project

- In the new Eclipse Lingua Franca IDE, select File->New->Project  (a General Project is adequate)
- Give the project a name, like "test"
- Right click on the project name and select New->File
- Give the new a name like "Minimal.lf" (with .lf extension).
- **IMPORTANT:** A dialog appears: Do you want to convert 'test' to an Xtext Project? Say YES.
- Start typing in Lingua-Franca! Try this:
```
  target C;
  reactor Main {
      timer t;
      reaction(t) {=
          printf("Hello World.\n");
      =}
  }
```
- When you save, generated code goes into `../runtime-EclipseXtext/<project_name>` relative to your Eclipse workspace directory. Compile and run that code:
```
  cd ~/runtime-EclipseXtext/test
  cc Minimal.c
  ./a.out
```
  This should print "Hello World".

#### 5. Running and Editing the C Target Tests in Eclipse

The tests provide many small, simple examples of LF programs.
Browsing them can be useful to learn the capabilities.

- In the new Eclipse, select File->New->Project  (a General Project is adequate)
- Unselect "Use default location"
- Navigate to the test directory, e.g. for the C target, `$LF/org.icyphy.linguafranca/src/test/src/C`

This will create a directory called src-gen in the test directory, e.g. for the C target, `$LF/src/test/src/C/src-gen`, open all the test .lf files,
and generate code from them into the src-gen directory. To run the tests manually, in a shell navigate to the src-gen directory, compile the C code with your favorite C compiler (cc or gcc, for example), and run the generated output file (./a.out, unless you specify an executable file name).

To browse and run the Accessors Target tests, see the [Accessors Target documentation](accessors-target).

#### Running the C Target Tests in Eclipse

The suite of regression tests can be run from within Eclipse (the initial Eclipse that has the org.icyphy.linguafranca project) as follows: 
- Use the Navigate->Open Type menu command and type in `LinguaFrancaGeneratorTest` and then Open.
- Right click on this file and select Run As->JUnit Test. 
- This will run all the regression tests in the `$LF/org.icyphy.linguafranca/src/test/src/` directory.

#### Working on the Lingua-Franca Compiler

The source code for the compiler is in the package `org.icyphy.linguafranca`.

- The grammar is in src->org.icyphy->LinguaFranca.xtext
- The code generator for the C target is in src->org.icyphy.generator->CGenerator.xtend
- The code generator for the Accessor target is in src->org.icyphy.generator->AccessorGenerator.xtend
- To add a code generator for a new target, edit src->org.icyphy.generator->LinguaFrancaGenerator.xtend

#### Troubleshooting

Eclipse is astonishingly brittle and the setup is rather complex. Many things can go wrong. Here are some hints for getting things working:

- If you did not clone the repo into the recommended directory, then importing the Team Project Set from `LinguaFrancaProjectSetHTTPS.psf` will result in Eclipse cloning a fresh copy of the lingua-franca repository; the clone will be located in `~/git/lingua-franca` (it will not use the clone that you obtained the `LinguaFrancaProjectSet.psf` from!). Note that, if you already have a clone in `~/git/lingua-franca`, that will simply be reused (not overwritten).

- Use `git status` to check for modified files and untracked files. Particularly suspicious are files with names like `.classpath` and `.project`. It is mysterious how these get modified, but we recommend trying `git stash` and removing all untracked files that you did not create yourself.  Alternatively, you can start with a fresh clone of the repo.

- You may have files in `src-gen` directories that are interfering with the build processes. For example, if you run `npm` to install Node.js modules, you will likely get many files that the build system will then try to compile. In theory, you should be able to remove all src-gen directories and then start again by generating the Xtext artifacts, as recommended above.

### Command-Line Compiler

The command-line compiler is an executable Java jar file that takes a .lf Lingua Franca file and generates code in the target language specified in that file. To build the command-line compiler from source code, assuming that LF is set to the absolute path that ends with `/lingua-franca/xtext` (see above):
```
cd $LF
./gradlew generateStandaloneCompiler
```

This will create a jar file in the following directory:

```
$LF/org.icyphy.linguafranca/build/libs/
```

You can run this command-line compiler on one of the C target tests `Minimal.lf` as follows:

```
cd $LF/org.icyphy.linguafranca/src/test/src/C/
java -jar $LF/org.icyphy.linguafranca/build/libs/org.icyphy.linguafranca-1.0.0-SNAPSHOT-all.jar Minimal.lf
```

This will create a directory called `src-gen` in parallel with your `src` directory that has the generated file `HelloC.c` and supporting files. You can compile and run those as follows:

```
cd ../src-gen
cc Minimal.c
./a.out
```

### Web-Based Editor

To create a web-based Lingua-Franca editor,

```
cd $LF
./gradlew jettyRun
```

If you then point your browser to http://localhost:8080, you should get a web-based editor. The above command will exit and shut down the web server when you hit return, so be sure to point your browser to localhost:8080 before typing return.

FIXME: What can I do with the web-based Lingua-Franca editor?  If I paste in the Minimal example from above, what happens?

### Compiling and Running Tests Using Gradle

FIXME: Watch this space for instructions.

### Compiling and Running Tests Using Maven

The following uses Maven (a build system for Java-based projects) to compile LF and run the regression tests:

```
cd $LF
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