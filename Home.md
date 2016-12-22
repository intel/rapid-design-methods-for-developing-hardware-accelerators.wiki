#Welcome to the *Rapid Design Methods for Developing Hardware Accelerators* Wiki

##Design flow from SW to Xeon/FPGA

0) Environment Setup: [Setup Instructions](Env-Setup.md)

1) Partition code into a Software Driver and a Software Version of the To-Be-Developed Hardware Accelerator: [Software first](Software-Only.md)

2) Accelerator Structure and SystemC Code Generation. [Code Generation](Code-Generation.md)

3) Kernel-Level Development and Testing: [Kernel development](Kernel-Development.md)

4) Accelerator-Level Development and Testing, Multiple AU Template [Memory Wrapper Integration](Memory-Wrapper-Integration.md)

5) High-Level Synthesis and Generated RTL: [HLS](HLS-Flow.md) 

6) Integration with CCIP RTL and hld_defines: [CCIP integration](CCIP-Integration.md)

7) ASE-level Testing of Complete System: [ASE testing](ASE-Testing.md)

8) Running Quartus: [Quartus flow](Quartus-Flow.md)

##Performance Simulator
1) User Guide for ASE Performance Simulator: [ASE Perf User Guide](ASE-perf.md)


## Case Studies ##

- [Multi-threaded Cycle Detection](Case-Study-Multi-threaded-Cycle-Detection.md)
- [Page Ranking](Case-Study-PageRank.md)
- [Sobel Filter](Case-Study-Sobel.md)
- [Vector Addition](Case-Study-Vectoradd.md)
- [Burrows Wheeler Exact Match](Case-Study-BWMatch.md)

## Reference Guides ##

1) [Python Interface Spec API](Python-API.md)

2) [Memory Interface Spec](Memory-API.md)

3) [HLS Interface Spec](HLS-IOLib-Spec.md)

