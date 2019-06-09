# Clone the Repository

    git clone https://github.com/icyphy/lingua-franca.git

# Eclipse Instructions

See ```lingua-franca/xtext/README.md

# Command-Line Instructions

The following uses Maven to compile LF and run the regression tests:

    cd lingua-franca/xtext
    mvn compile
    mvn verify

To run the tests faster:

    mvn -T 1C -o test -pl :org.icyphy.linguafranca.tests -am

To run the tests in just one file:

    mvn -Dtest=LinguaFrancaGeneratorTest test