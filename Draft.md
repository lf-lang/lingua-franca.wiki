
# Unique Reactor Names

The new import system as described above ensures that reactor names within a single `.lf` file are unique. In case reactors with the same name are imported from different `.lf` files, the renaming mechanism needs to be used in order to resolve the name conflict. The same applies if the given `.lf` file defines some reactors and tries to import other reactors with the same name. Consider this LF file:

```
\\ Foo.lf
import Foo as Bar from "Bar.lf"
import Foo as Baz from "Baz.lf"

reactor Foo {
  \\ ...
}
```
In the scope of this file, three reactor declarations are visible: `Foo`, `Bar` and `Baz`, although the actual reactors have the same name `Foo`.

## Unique Reactor Names in Target Code

While the mechanism above effectively ensures uniqueness in a single LF file, this uniqueness is surprisingly hard to ensure in generated target code. C has an obvious problem here as it places all generated code in a single file. While the name conflict in the above code can be solved by generating code for three reactors named `Bar`, `Baz` and `Foo`, it breaks as soon as another file of the same LF program uses `import Foo from "Bar.lf"`. Then there would be two definitions of the reactor Foo that cannot be resolved.

Now you would probably expect that splitting the generated code into multiple files solves the issue, but unfortunately this is not true. If anything, it makes the problem more subtle. The C++ code generated from the above example would likely look something like this:
```
// Foo.hh
#include <reactor-cpp/reactor-cpp.hh>

#include "Bar.hh"
#include "Baz.hh"

// do the renaming
using Bar = Foo;
using Baz = Foo;

class Foo : public reactor::Reactor {
};
```
This will cause a compile error as there are multiple definitions of `Foo`. While renaming is possible in C++ with the `using` keyword (`typedef` works as well), the thing being renamed needs to be already visible in the scope. So there are multiple definitions of `Foo` as all the files `Bar.hh`, `Baz.hh` and `Foo.hh` define this class. We need a mechanism to distinguish the different definitions of `Foo`.

There is another issue that stems from the fact that the semantics of imports in LF are different from the include semantics of C++. Consider this example:
```
\\ Baz.lf
reactor Foo {
  \\ ...
}
```
```
\\ Bar.lf
import Foo from "Baz.lf"

reactor Foo {
  foo = new Foo()
  \\ ...
}
```
```
\\ Foo.lf
import Bar from "Bar.lf"
main reactor Foo {
  bar = new Bar()
  \\ ...
}
```
This is valid LF code. Although `Bar.lf` imports `Foo` and `Foo.lf` imports from `Bar.lf`, the definition of `Foo` in `Baz.lf` is not visible in `Foo.lf`. This 'hiding', however, does not easily propagate to the generated code. In C, there will be an error because both definitions of `Foo` are placed in the same file. In C++, the different definitions of `Foo` are placed in different files, but there will still be an error. The generated C++ code would look something like this:
```
\\ Baz.hh
#include <reactor-cpp/reactor-cpp.hh>

class Foo : public reactor::Reactor {
  // ...
};
```
```
\\ Bar.hh
#include <reactor-cpp/reactor-cpp.hh>

#include "Baz.hh"

class Bar : public reactor::Reactor {
  Foo foo;
  // ...
};
```
```
\\ Foo.hh
#include <reactor-cpp/reactor-cpp.hh>

#include "Bar.hh"

class Foo : public reactor::Reactor {
  Bar bar;
  // ...
};
```
This will produce an error due to multiple definitions of `Foo` being visible in `Foo.hh`. The problem is that any include in `Bar.hh` becomes also visible in `Foo.hh`. So there is a name clash due to the way C++ includes work and that is hard to avoid.


## Possible Solutions

In conclusion from the above section, translating the file based scoping of reactor names that we have in LF to generated target code is not trivial. Any sensible solution will need to establish a mechanism to ensure that any two distinct reactors in LF are also distinct in target code.

### Namespaces

## Unique Reactor Names in our Tools

In our last meeting (Tue 2020-08-04), I said that there are other places where we care about unique names: our tools such as the diagram view or the trace generator that I implemented for C++ and that we cannot ensure that names are unique at the moment. However, while thinking about it a bit more I realized that this is not much of an issue. Ambiguous names of reactor types are not a big problem for the diagram view. Since clicking on the nodes jumps directly to the reactor definition, the ambiguity in the names can easily be resolved.

For the tracing, I realized that it is not the name of the reactor type that matters, but the name of the instance. These are unique fully-qualified names already. For instance `main.foo.bar.r0`, denotes the reaction with priority 0, of a reactor instance called `bar` that is contained by the reactor instance `foo`, which is in turn contained by the main reactor.
