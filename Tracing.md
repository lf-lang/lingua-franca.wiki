Tracing is a powerful tool when it comes to analysis and debugging of applications. Unfortunately, most tracing tools that are readily available are designed specifically for analyzing processes, threads and system calls. Specialized tools are required to enable analysis that is tailored to an alternative model of computation such as Reactors. The tools should be capable of understanding the fundamental concepts of the model, such as the distinction between logical and physical time, as well as structural units such as reactors and reactions. This page gives an overview of the currently supported trace mechanism, as well as an outline of alternative tools that could be useful in the future.

## Overview

Tracing in Lingua Franca is based on three third-party tools. [LTTng](https://lttng.org/docs/v2.12/) is used to instrument the Lingua Franca program and to record traces in the [CTF](https://diamon.org/ctf/), which minimizes the overhead of instrumentation. Chrome (or Chromium) has a build in [trace viewer](https://www.chromium.org/developers/how-tos/trace-event-profiling-tool) that is used to visualize the recorded trace data in a reactor-specific way. Since the Chrome trace-viewer cannot read CTF traces directly, we use [Babeltrace2](https://babeltrace.org/) to convert the recorded CTF trace to a json file that the Google trace viewer can load.

## Usage

Tracing is currently only supported for the C++ target. Some helper scripts that we will use below, can be found in the [reacor-cpp repository](https://github.com/tud-ccc/reactor-cpp/tree/master/tracing).

1. Build and install the user space tools of LTTng (lttng-ust) as described [here](https://lttng.org/docs/#doc-installing-lttng). On Arch, there is a community package available `pacman -Sy lttng-ust`.
2. Build and install Babeltrace2 and its python bindings as described [here](https://github.com/efficios/babeltrace/blob/stable-2.0/README.adoc).
3. Modify the target declaration of your Lingua Franca program to enable tracing:
```
target Cpp {
    tracing: true
};
```
4. Build the Lingua Franca program. The current build process is not very robust and does not automatically rebuild the reactor-cpp framework with tracing support if an earlier build exist. Be sure to remove all build artifacts `rm -r bin build include lib share src-gen` before triggering a new build.
5. Start a LTTng user space session by simply running the `start_tracing.sh` script. This will print the directory in which the recorded traces will be placed.
6. Run your instrumented Lingua Franca application.
7. Stop the LTTng session using `stop_tracing.sh`.
8. Convert the recorded CTF trace to a json file using `ctf_to_json.py <lttng-session-dir>`. `<lttng-session-dir>` is the output directory reported by `start_tracing.sh`. By default, this produces a file `trace.json`. Optionally, the default output file can be overridden using `-o` or `--output`.
9. Open Chrome (or Chromium) and go to `about://tracing`. Load the previously generated json file to visualize it.

## The Trace View

![Screenshot_20200512_165849](https://user-images.githubusercontent.com/6460123/81709144-fcb29a00-9471-11ea-9032-95cb6a368e98.png)





