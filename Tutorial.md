Lingua Franca (LF) is a polyglot coordination language for concurrent and possibly time-sensitive applications ranging from low-level embedded code to distributed cloud and edge applications. On Oct. 8, 2021, we offered a tutorial on Lingua Franca for the EMSOFT conference, a part of ESWEEK.
A [video playlist](https://youtube.com/playlist?list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o) recording is available in six segments, as detailed below.

**Useful links:**

* This page: [[https://esweek.lf-lang.org/]]
* [Complete video playlist](https://youtube.com/playlist?list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o)
* [Part I: Introduction](#introduction)

<a name="introduction"></a>
# Part I: Introduction

This part briefly describes the background of the project and explains how to get started with the software.

**Useful links:**
* [Complete video of part I](https://youtu.be/7vkhX5tS_oI). 

<div display=inline-block>
<img style="float: right;" src="img/tutorial/vm.png" width=auto display=inline-block>

| Contents |
|----------|
| [Introduction](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=0s) |
| [Motivation](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=61s) |
| [Overview of this tutorial](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=185s) |
| [History of the project](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=668s) |
| [Participating](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=897s) |
| [Getting started](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=925s) |
| [Native releases (Epoch IDE and lfc)](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=1063s) |
| [Virtual Machine with LF pre-installed](https://www.youtube.com/watch?v=7vkhX5tS_oI&list=PL4zzL7roKtfXyKE3k8lOwPub9YEjulS4o&index=1&t=1311s) |
</div>

* Virtual machine image: [[https://vm.lf-lang.org/]]: download the `Ubuntu-for-LF.ova` image and import into your favorite virtualization software (e.g., VirtualBox or VMWare Player). Start the VM and run Epoch IDE by clicking on the icon on the left.
* Epoch IDE and lfc command-line compiler: [[https://releases.lf-lang.org/]]. Add `lfc` (and `epoch`) to your `$PATH` environment variable.
* Requirements for each target language: [[https://reqs.lf-lang.org/]] (we use the C target here).

# Tutorial Outline
The tutorial starts at 9 AM EST (6AM PST). All times are given in EST.

* [Introduction](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gefdf7066c3_0_10) (9:00) [Edward A. Lee] 
* [Getting Started](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf4fb9a6a5c_0_177) (9:05) [Marten Lohstroh]
* 5-minute Q&A (9:15)
* [Hello World](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_29) (9:20) [Marten Lohstroh]
  * Reaction to `startup`
  * Inspect Generated Code
  * State Variables
  * Timers
  * Simple Composition
  * Parameters
* [Diagrams](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_37) (9:35) [Alexander Schulz-Rosengarten]
* Other Targets
  * [C++](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_47) (9:40) [Christian Menard]
  * [Python](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_56) (9:48) [Soroush Bateni]
  * [Demo: Piano Synth](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_64) (9:56) [Steven Wong]
  * [TypeScript](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_215) (10:04) [Marten Lohstroh]
  * [Rust](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_75) (10:12) [Clément Fournier]
* 5-minute Q&A (10:20)
* [Basic Concepts](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_87) (using Reflex Game) (10:25) [Edward A. Lee]
  * Reaction Ordering
  * Causality Loops
  * Physical Time vs. Logical Time
* [Demo: Reflex Game in Python](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf1e472d539_2_31) [Steven Wong]
* [Demo: Rhythm](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_184) (10:40) ([download sources](https://rhythm.lf-lang.org/)) [Soroush Bateni]
* 5-minute Q&A
* Concurrency & Performance
  * [Banks and Multiports](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_104) (10:55) [Christian Menard]
  * [Utilizing Multicore](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_112) (11:00) [Marten Lohstroh]
  * [Tracing](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6d993a620_10_6) (11:05) [Hokeun Kim]
  * [Performance](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_136) (11:10) [Christian Menard]
  * [Federated Execution](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_128) (11:15) [Soroush Bateni]
* 5-minute Q&A
* Ongoing Research
  * [Overview](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf568927142_0_0) (11:30) [Marten Lohstroh]
  * [AUTOSAR](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf60493705e_1_10) (11:35) [Christian Menard]
  * [Autoware/Carla](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6d993a620_5_13) (11:40) [Soroush Bateni]
  * [Bare Iron Platforms](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf60493705e_1_20) (11:55) [Efsane Soyer]
  * [Modal Models](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf60493705e_1_25) (12:00) [Alexander Schulz-Rosengarten]
  * [Automated Verification](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf60493705e_1_30) (12:05) [Shaokai Lin]
  * [Secure Federated Execution](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf4fb9a6a5c_0_7) (12:10) [Hokeun Kim]
  * [LF Language Server](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf4fb9a6a5c_0_171) (12:15) [Peter Donovan]
* 10-minute Q&A (12:20)
* [Closing remarks](https://docs.google.com/presentation/d/14cfIMmkBFwt6NOj2ujVs7YXPAXYsoHgLS2rUgBM-Deg/present#slide=id.gf6dc7b9043_3_14) (12:30) [Edward A. Lee]
