# Welcome to the *Rapid Design Methods for Developing Hardware Accelerators* Wiki

## Design flow from SW to Xeon/FPGA

0) Environment Setup: [Setup Instructions](Env-Setup)

1) Partition code into a Software Driver and a Software Version of the To-Be-Developed Hardware Accelerator: [Software first](Software-Only)

2) Accelerator Structure and SystemC Code Generation. [Code Generation](Code-Generation)

3) Kernel-Level Development and Testing: [Kernel development](Kernel-Development)

4) Accelerator-Level Development and Testing, Multiple AU Template [Memory Wrapper Integration](Memory-Wrapper-Integration)

5) High-Level Synthesis and Generated RTL: [HLS](HLS-Flow) 

6) Integration with CCIP RTL and hld_defines: [CCIP integration](CCIP-Integration)

7) ASE-level Testing of Complete System: [ASE testing](ASE-Testing)

8) Running Quartus: [Quartus flow](Quartus-Flow)

## Chisel-based Hardware Design (beta)
We provide an alternative to SystemC-based hardware creation flow which is Chisel-based.

0) [Introduction](https://github.com/intel/rapid-design-methods-for-developing-hardware-accelerators/wiki/Chisel-based-HW-design)
1) [Chisel HW library](https://github.com/intel/rapid-design-methods-for-developing-hardware-accelerators/wiki/Chisel-based-HW-design#chisel-hw-library)
2) [Vector Add Example](https://github.com/intel/rapid-design-methods-for-developing-hardware-accelerators/wiki/Chisel-based-HW-design#vectoradd)
3) [Integration of a Chisel accelerator](https://github.com/intel/rapid-design-methods-for-developing-hardware-accelerators/wiki/Chisel-based-HW-design#chisel-integration-flow)
4) [ASE simulation and host code](https://github.com/intel/rapid-design-methods-for-developing-hardware-accelerators/wiki/Chisel-based-HW-design#ase-simulation)

## Performance Simulator
1) User Guide for ASE Performance Simulator: [ASE Perf User Guide](ASE-perf)

## Tutorials

- [Memory Copy](Case-Study-Memcpy)

- [Vector Addition](Case-Study-Vectoradd)

- [Multi-threaded Cycle Detection](Case-Study-Multi-threaded-Cycle-Detection)

## Design Examples

- [Page Ranking](Case-Study-PageRank)

- [Sobel Filter](Case-Study-Sobel)

- [Burrows Wheeler Exact Match](Case-Study-BWMatch)

## Reference Guides

1) [Python Interface Spec API](Python-API)

2) [Memory Interface Spec](Memory-API)

3) [HLS Interface Spec](HLS-IOLib-Spec)

