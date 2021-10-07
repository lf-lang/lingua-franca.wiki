__This is a work in progress for now, being built.__

# Getting Started
If you are participating in the tutorial, we ask that you prepare by completing __one__ of the following steps (ordered by increasing difficulty):
1. __Easy__: Download and Import VM Image
2. __Medium__: Download and Install Pre-built Epoch/Lfc
3. __Advanced__: [[Download and Initialize LF Developer Environment|Downloading and Building]]

During the tutorial itself, we only go over step 1 and 2.

## Download and Import VM Image
1. Go to [[https://vm.lf-lang.org/]] and download the `Ubuntu-for-LF.ova` image.
2. Open your favorite virtualization software (e.g., VirtualBox or VMWare Player) and import the image.
3. Start the VM and run Epoch IDE by clicking on the icon on the left.

## Download and Install Pre-built Epoch/Lfc
1. Go to [[https://releases.lf-lang.org/]] and download the latest build artifacts that are compatible with your system.
2. __(Optional)__ Add `lfc` (and `epoch`) to `$PATH`.
3. Run Epoch IDE.

# Outline
* Introduction [Edward] (5)
* Prerequisites [Marten] (10)
  * Downloading (Epoch, lfc, and/or VM)
  * New Tutorial Project (Hello World)
* Q&A (5)
* Hello World [Marten] (15)
  * Reaction to startup
  * Show generated code
  * State Variables
  * Timers
  * Simple composition
  * Parameters
* Diagrams [Alex] (5)
* Other Targets (40)
  * C++ [Christian] (8)
  * Python [Soroush] (8)
  * Demo: Piano Synth [Steven] (8)
  * TypeScript (simple webserver) [Marten] (8)
  * Rust (mutability, Rust typesystem) [Clément] (8)
* Q&A (5)
* Demo: Reflex Game [Edward] (5)
* **90-minute mark**
* Basic Concepts (using Reflex Game) [Edward] (10)
  * Reaction Ordering
  * Causality Loops
  * Physical Time vs. Logical Time
* Demo: Rhythm [Soroush] (10)
* Q&A (5)
* Concurrency & Performance
  * Banks and multiports [Christian] (5)
  * Multicore demo [Marten] (5)
  * Tracing [Hokeun] (5)
  * Performance [Christian] (5)
  * Federated execution [Soroush] (10)
* Demo: Distributed database (10)
* **155-minute mark**
* Q&A (5)
* Ongoing Research (5 min each)
  * Introduction (slides) [Marten]
  * AUTOSAR (slides) [Christian]
  * Carla, LGSVL, Autoware/ROS (slides + video) [Soroush] (10)
  * Bare Iron (demo + PRET slides + also mention Patmos) [Efsane]
  * Modal models (demo) [Alex]
  * Verification (centralized intersection UCLID demo) [Shaokai]
  * Security (slides) [Hokeun]
  * LSP (1 slide + demo?) [Peter]
* Q&A (10)
* Closing remarks [Edward] (5)
* 215-minute mark (10 mins slack)