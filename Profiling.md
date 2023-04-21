In addition to our tracing tools for [C](https://www.lf-lang.org/docs/handbook/tracing?target=c) and [C++](https://www.lf-lang.org/docs/handbook/tracing?target=cpp), profiling can be a valuable tool for analyzing code performance and finding bottlenecks. This page gives a brief overview of some profiling tools and their usage.

# Valgrind

Valgrind is mostly known for its memcheck tool, but it also comes with a code profiler called callgrind and a tool for analyzing cache misses called cachegrind. To use these tools, the binary that should be analyzed simply needs to be run like this: `valgrind --tool=callgrind <binary> <args...>?`. The cachegrind tool can be used simply by replacing `callgrind` with `cachegrind`. Both tools will produce an output file `callgrind.out.nnnnnn` or `cachegrind.out.nnnnnn` where `nnnnnn` denotes an integer number. These files can be opened with a tool called `kcachegrind`. `kcachegrind` provides detailed information on how often each function is called and for how many percent of the overall execution time this function is responsible. For each function, kcachegrind can show a call graph (see the screenshot below) and also provide detailed performance characteristics down to the instruction level. The output of kcachegrind is most useful if debug symbols are present. Therefore, a LF program should be compiled with the target property `build-type: RelWithDebInfo`  or passing the `--build-type RelWithDebInfo` command line argument to lfc.
![Screenshot_20230421_122635](https://user-images.githubusercontent.com/6460123/233613604-d9f3a753-7948-419b-8a6c-500b0e0971a8.png)


# Perf

**TODO** (Shaokai)