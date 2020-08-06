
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
reactor Foo {
  bar = new Bar()
  \\ ...
}
```
This is valid LF code. Although `Bar.lf` imports `Foo` and `Foo.lf` imports from `Bar.lf`, the definition of `Foo` in `Baz.lf` is not visible in `Foo.lf`. This 'hiding', however, does not easily propagate to the generated code. In C, there will be an error because both definitions of `Foo` are placed in the same file. In C++, the different definitions of `Foo` are placed in different files, but there will still be an error.