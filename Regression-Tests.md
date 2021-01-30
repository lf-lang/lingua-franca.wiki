Lingua Franca comes with an extensive set of regression tests. System tests are located in the `test` directory at the root of the LF repo, with one subdirectory per target language. These tests consist of LF programs that are code generated and executed to test various features of the languages. Unit tests are located in `xtext/org.icyphy.linguafranca.tests` in the `src/org/icyphy/tests` subdirectory. These use junit.

If you encounter a bug or add some enhancement to Lingua Franca, then you should create a regression test either as a system test or a unit test and issue a pull request. System tests are particularly easy to create since they are simply Lingua Franca programs that either compile and execute successfully (the test passes) or fail either to compile or execute.

## Running System Tests

To run the regression tests for the C target, do this:
```
    run-lf-tests C
```
This will (re)build the compiler, if necessary, using your local clone of the repository, and then run the C target tests.
The argument `C` specifies to run all the tests for the C target. You can alternatively specify `Cpp` to run the C++ tests, `TS` to run the TypeScript tests, or `Python` to run the Python tests.
The final result should look something like this:
```
    Number of tests passed: (153/153)
```
If any test fails, these two numbers will not match.

## Running Unit Tests

FIXME: How to do this from the command line?

FIXME: How to do this from Eclipse? The following instructions do not work:

The unit tests can be run from within Eclipse (**the initial Eclipse that has the org.icyphy.linguafranca project, not the LF IDE**) as follows: 
- Use the Navigate->Open Type menu command and type in `LinguaFrancaGeneratorTest` and then Open.
- **FIXME: The following should not be necessary:** Click anywhere in the body of the `checkCTestModels()` method in that file.
- Right click and select Run As->JUnit Test. 
- This will run all the regression tests in the `$LF/xtext/org.icyphy.linguafranca/src/test/` directory.

## Adding and Editing Tests in Eclipse

The built-in regression tests provide many small, simple examples of LF programs. Browsing them can be useful to learn the capabilities, so we strongly recommend creating a project for this.

- In the LF IDE Eclipse, select File->New->Project  (a General Project is adequate)
- Give the project a name, e.g. `CTests`.
- Unselect "Use default location"
- Navigate to the test directory, e.g. for the C target, `$LF/xtext/org.icyphy.linguafranca/src/test/C` where `$LF` is the root of your git clone of the lingua-franca repo.
- Open any one of the `.lf` files.
- **IMPORTANT:** A dialog appears: Do you want to convert 'test' to an Xtext Project? Say YES.

This will create two directories called `src-gen` and `bin` in the `$LF/xtext/org.icyphy.linguafranca/src/test/C` directory. Eclipse populates these directories with generated and compiled code. You can run the programs in the `bin` directory.

## Continuous Integration

FIXME: Add information here and links to how the regression tests are being run.

See [`.travis.yml`](https://github.com/icyphy/lingua-franca/blob/master/.travis.yml) file for the latest commands to run the tests using Gradle.

