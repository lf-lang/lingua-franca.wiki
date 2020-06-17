_The following topics are meant as collections of design ideas, with the purpose of refining them into concrete design proposals._

# Generics
Reactor classes can be parameterized with type parameters as follows:
```
reactor Foo<S, T> {
    input:S;
    output:T;
}
```

## Type Constraints
We could like to combine generics with type constraints of the form `S extends Bar`, where `Bar` refers to a reactor class or interface. The meaning of extending or implementing a reactor class will mean something different from what this means in a target language that features object orientation (OO). We will probably want to leverage target-language OO mechanisms, but it is not yet clear what this will look like.

# Interfaces

# Inheritance

