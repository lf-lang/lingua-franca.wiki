## System Tests
Lingua Franca comes with an extensive set of regression tests. System tests are located in the `test` directory at the root of the LF repo, with one subdirectory per target language. These tests consist of LF programs that are code generated and executed to test various features of the languages. The tests are automatically indexed by our JUnit-based test infrastructure, which is located in `xtext/org.icyphy.linguafranca.tests`. Each target has its own class in the `runtime` package, with a number of test methods that correspond to particular test categories, such as `generic`, `concurrent`, `federated`, etc. A test can be associated with a particular category by placing it in a directory that matches its name. For instance, we can create a test (e.g., `Foo.lf`) in `test/C/src/concurrent`, which will then get indexed under the target `C` in the category `concurrent`. Files placed directly in `test/C/src` will be considered `generic` `C` tests, and a file in a directory `concurrent/federated` will be indexed as `federated` (corresponding to the nearest containing directory).

**Caution**: adding a _new_ category requires updating an enum in `TestRegistry.java` and adding a `@test`-labeled method to `TestBase`. 

One can invoke only the tests in the `concurrent` category by using the following command (with `xtext` being the current working directory):
```
./gradlew test --tests org.icyphy.tests.runtime.CTest.runConcurrentTests
```
To run _all_ system tests for the C target, instead run:
```
./gradlew test --tests org.icyphy.tests.runtime.CTest.*
```
We also have a Bash script called `run-lf-tests` in `bin`, which takes the target as a parameter:
```
    run-lf-tests C
```
### Known Failures
Sometimes it is useful to retain tests that have a known failure that should be addressed at a later point. Such tests can simply be put in a directory called `failed`, which will tell our test indexing code to exclude it.

### Examples
All files in our `example` directory are also indexed automatically. This is to assure they will continue to function correctly as our compiler evolves. All files in the `example` category will be parsed, but only files in a `test` directory will be recognized as tests proper, meaning they must also build and execute successfully in order not to be reported as a failure.

### Test Output
Tests are grouped by target and category. It is also reported when, for a given category, there are other targets that feature tests that are missing for the target under test. Tests that either do not have a main reactor or are marked as known failures are reported as "ignored." For all the tests that were successfully indexed, it is reported how many passed. For each failing test, diagnostics are reported that should help explain the failure. Here is some sample output for `Ctest.runConcurrentTests`, which runs tests categorized as `concurrent` for the `C` target:

```
CTest > runConcurrentTests() STANDARD_OUT
    ==============================================================================
    Target: C
    Description: Run concurrent tests.
    ==============================================================================

    ==============================================================================
    Category: CONCURRENT
    ==============================================================================
    ------------------------------------------------------------------------------
    Ignored: 0
    ------------------------------------------------------------------------------

    ------------------------------------------------------------------------------
    Covered: 29/33
    ------------------------------------------------------------------------------
    Missing: src/concurrent/BankToBank.lf
    Missing: src/concurrent/BankToBankMultiport.lf
    Missing: src/concurrent/BankToBankMultiportAfter.lf
    Missing: src/concurrent/BankToMultiport.lf

    ------------------------------------------------------------------------------
    Passing: 29/29
    ------------------------------------------------------------------------------

```

### Running JUnit Tests from Eclipse
It is also possible to invoke tests in Eclipse. Simply navigate to the source file in the package explorer, right click on it and select `Run As JUnit Test`. To invoke particular tests, open the file, right click on a method labeled as `@test` and again run it as a JUnit test.

### Adding and Editing Tests in the LF IDE
The built-in regression tests provide many small, simple examples of LF programs. Browsing them can be useful to learn the capabilities, so we strongly recommend creating a project for this.

- In the LF IDE Eclipse, select File->New->Project  (a General Project is adequate)
- Give the project a name, e.g. `CTests`.
- Unselect "Use default location"
- Navigate to the test directory, e.g. for the C target, `$LF/test/C/src` where `$LF` is the root of your git clone of the lingua-franca repo.
- Open any one of the `.lf` files.
- **IMPORTANT:** A dialog appears: Do you want to convert 'test' to an Xtext Project? Say YES.

This will create two directories called `src-gen` and `bin` in the `$LF/test/C` directory. Eclipse populates these directories with generated and compiled code. You can run the programs in the `bin` directory.

## Unit Tests
We also maintain a set of unit tests that focus on various aspects of the LF compiler. They are located in the `compiler` package in `xtext/org.icyphy.linguafranca.tests`. These tests can also be invoked from Eclipse as describe above, or from the command line as follows:
```
./gradlew test --tests org.icyphy.tests.compiler.*
```

## Reporting Bugs
If you encounter a bug or add some enhancement to Lingua Franca, then you should create a regression test either as a system test or a unit test and issue a pull request. System tests are particularly easy to create since they are simply Lingua Franca programs that either compile and execute successfully (the test passes) or fail either to compile or execute.

## Code Coverage
Code coverage is automatically recorded when running tests. After completing a test run, a full report can be found in `$LF/xtext/org.icyphy.linguafranca.tests/build/reports/html/jacoco/index.html`. Note that this report will only reflect the coverage of the test that have actually executed. It is possible to obtain the full report without waiting for all the tests to complete by running the following command which only parses and generates code for system tests (instead of building and executing them, too): 
```
`./gradlew test --tests org.icyphy.tests.runtime.compiler.CodeGenCoverage.*`
```
## Continuous Integration
Each push or PR will trigger all tests to be run on Github Actions. It's configuration can be found [here](https://github.com/icyphy/lingua-franca/blob/master/.github/workflows/build.yml).