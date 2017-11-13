We provide an alternative to SystemC-based hardware creation flow which is Chisel-based (see what Chisel is [here](https://github.com/freechipsproject/chisel3)). SW, ASE, Quartus and integration flows can be reused from the original flow. All components that we provide use valid/ready handshake that is abstracted away by Chisel's DecoupledIO class.

## Chisel HW library
0) Common types - AccioTypes.scala inside accio src directory
1) Load/store units - AccIn.scala, AccOut.scala inside accio src directory
2) Memory arbiter - MemArbiter.scala inside accio src directory
3) Type packer/unpacker - TypeRepacker.scala inside accio src directory
4) Sdf actor - SDFActor.scala inside dataflow-building-blocks src directory

### Load/store units
AccIn can be used to support multiple cacheline-level read burst requests to memory. They handle buffering for outstanding requests and provide in-order responses to accelerator.
Ports with types ```AccMemBurstRdReq```, ```AccMemRdResp``` are to be used on accelerator side.
Ports with types ```MemRdReq```, ```MemRdResp``` are used on the memory side (see AccioTypes for details)

AccUserIn can be used to requests user objects (of type different than the cacheline). It supports parallel user data in responses. So one can use it to create a load unit to request, for example, 16 pixels (assuming Pixel is a user class) per response, by instantiating:

```new AccUserIn(new Pixel, 16, BUF_SIZE)```

Ports with types ```AccMemBurstRdReq```, ```AccMemUserRdResp``` are to be used on accelerator side.
Ports with types ```MemRdReq```, ```MemRdResp``` are used on the memory side (see AccioTypes for details)

AccOut is used to send cache-line based write requests to memory
Ports with types ```AccMemBurstWrReq```, ```AccMemBurstWrData``` are to be used on accelerator side.
Ports with types ```MemWrReq```, ```MemWrResp``` are used on the memory side (see AccioTypes for details)


### Memory arbiter
Provides a round-robin arbitration between multiple load (ReadMemoryArbiter) or store units (WriteMemoryArbiter) as well as steering of responses. It modifies the tag to append the load/store unit unique id and use it to steer responses.

### TypeRepacker
A generic component used to convert data of one type to data of another type while data is streaming through it. 
Currently, only supports cases when data width of one type is divisible by data width of the other type. A common use of this component is to split a cacheline into objects of user type (including just reinterpretation of type if the data width of both types is the same). Similarly, it can be used to produce cachelines to write to memory while receiving user data on the input side. This is the reason we do not have AccUserOut, because a TypeRepacker chained with an AccOut achieves the goal. TypeRepacker has a companion object (see Scala's companion object) that allows to use it in design by chaining:

```scala
va.io.in1 <> TypeRepacker(accin1.io.acc_out, to = va.io.in1.bits) 
```

This connects the output ```acc_out``` of a load-unit ```accin1``` to an instance of ```TypeRepacker``` (also created in the companion object) that converts it to type of ```va.io.in1.bits``` and returns the DecoupledIO version of the output of corresponding type that can be connected directly to an accelerator input. 

### SDFActor
This is an abstraction that implements a static data flow actor. It supports variable number of inputs and outputs, all of which are DecoupledIO (valid/ready/data triples). It fires when all inputs are valid and all outputs are ready and evaluates an arbitrary user function ```func```. In case if the ```func``` is not implemented, only tokens will be sent (data being "don't care"). This may be useful for early performance modeling and analysis.

## VectorAdd
To show how those components work together, we suggest you explore this example. Here's the definition of class ```VecAddNoConfig``` from file VectorAdd.scala inside VectorAdd folder:

```scala
class VecAddNoConfigIO[T <: UInt](val gen : T, val vecLen : Int)(implicit params : AccParams) extends Module {
  val io = IO(new Bundle {
    val acc_rd_req1 = Flipped(Decoupled(new AccMemBurstRdReq))
    val acc_rd_req2 = Flipped(Decoupled(new AccMemBurstRdReq))
    val acc_wr_req = Flipped(Decoupled(new AccMemBurstWrReq))
    val mem_rd_req  = Decoupled( new MemRdReq) 
    val mem_rd_resp  = Flipped(Decoupled( new MemRdResp))
    val mem_wr_req  = Decoupled( new MemWrReq)
    val mem_wr_resp  = Flipped(Decoupled( new MemWrResp))
  })
}
```
A good idea is to have the IO for your accelerator block be defined in a separate class. The bottom 4 ports correspond to the memory side and will be connected to a memory bus either in a testbench or later in integration with RTL.
The top 3 ports are request ports for two load units and one store unit. It is a convenient way to have control over accelerator requests in a testbench as opposed to fill a config structure in a testbench and then parse it in accelerator code. One can always create a module that will have a config input instead of these 3 ports, will instantiate the module above and provide necessary logic to parse config and make requests (see VectorAddTop module in the same file).

```scala
class VecAddNoConfig[T <: UInt](gen : T, vecLen : Int)(implicit params : AccParams) extends VecAddNoConfigIO(gen, vecLen){
  val va = Module(new SDFActor(2,1) {
    override lazy val io = IO(new ActorIO {
      val in1 = In(Vec(vecLen, gen), 1) 
      val in2 = In(Vec(vecLen, gen), 1) 
      val out = Out(Vec(vecLen, gen), 1) 
    })
    
    override def func = {
      io.out.bits := Vec.tabulate(vecLen) {i => io.in1.bits(i) + io.in2.bits(i) }
    }
  })
  val accin1 = Module (new AccIn(32))
  val accin2 = Module (new AccIn(32))
  val accout = Module (new AccOut)
  
  (io.mem_rd_req, io.mem_rd_resp) <> ReadMemArbiter(List(accin1, accin2))
  (io.mem_wr_req, io.mem_wr_resp) <> (accout.io.mem_out,accout.io.mem_in) 
  
  va.io.in1 <> TypeRepacker(DecoupledStage(accin1.io.acc_out), to = va.io.in1.bits) 
  va.io.in2 <> TypeRepacker(DecoupledStage(accin2.io.acc_out), to = va.io.in2.bits)
  
  accout.io.acc_data_in <> TypeRepacker(DelayModel(DecoupledStage(va.io.out),10, 2), to = accout.io.acc_data_in.bits) 
  //accout.io.acc_data_in <> TypeRepacker(DecoupledStage(va.io.out), to = accout.io.acc_data_in.bits) 
  
  accin1.io.acc_in <> io.acc_rd_req1
  accin2.io.acc_in <> io.acc_rd_req2
  accout.io.acc_req_in <> io.acc_wr_req
}
```
Above is a complete definition of the VectorAdd accelerator that uses most of our HW library components. 

```scala
  val va = Module(new SDFActor(2,1) {
    override lazy val io = IO(new ActorIO {
      val in1 = In(Vec(vecLen, gen), 1) 
      val in2 = In(Vec(vecLen, gen), 1) 
      val out = Out(Vec(vecLen, gen), 1) 
    })
    
    override def func = {
      io.out.bits := Vec.tabulate(vecLen) {i => io.in1.bits(i) + io.in2.bits(i) }
    }
  })
```

First part is the VectorAdd kernel definition that is using the SDFActor abstraction. Note how the IOs are defined. First, we extend the SDFActor(2,1) which says that we will have 2 inputs and 1 output. Then the IOs are defined. Then we override function ```func``` to perform actual vector addition. 

```scala
  val accin1 = Module (new AccIn(32))
  val accin2 = Module (new AccIn(32))
  val accout = Module (new AccOut)

  
  (io.mem_rd_req, io.mem_rd_resp) <> ReadMemArbiter(List(accin1, accin2))
  (io.mem_wr_req, io.mem_wr_resp) <> (accout.io.mem_out,accout.io.mem_in) 
```

Then, we instantiate load units used to drive both inputs of the vector add. The numeric value in AccIn constructor is the buffer size, or how many outstanding requests this load unit may have at the same time. AccOut does not have a buffer as we currently only have a version that does not wait for write responses/acknowledgement. 

The next part is how we connect the memory side ports of the load/store units to the primary IOs. Since we have two load units, we use a ReadMemArbiter class which has a companion object that creates a read arbiter, takes a list of load units and performs all necessary connections. It returns memory-level interface that we connect to the primary IOs of the accelerator. "<>" is used in Chisel to connect bundles. We overloaded this operator to connect pairs of memory read/response ports in AccioTypes.scala. 

```scala
  va.io.in1 <> TypeRepacker(DecoupledStage(accin1.io.acc_out), to = va.io.in1.bits) 
  va.io.in2 <> TypeRepacker(DecoupledStage(accin2.io.acc_out), to = va.io.in2.bits)

  accout.io.acc_data_in <> TypeRepacker(DelayModel(DecoupledStage(va.io.out),10, 2), to = accout.io.acc_data_in.bits) 
  //accout.io.acc_data_in <> TypeRepacker(DecoupledStage(va.io.out), to = accout.io.acc_data_in.bits) 
  
  accin1.io.acc_in <> io.acc_rd_req1
  accin2.io.acc_in <> io.acc_rd_req2
  accout.io.acc_req_in <> io.acc_wr_req
```

The top part of this block of code is responsible for getting data from a load unit to the vector add kernel (the one that extends the SDFActor). We use TypeRepacker to convert a stream of cachelines to the vector of values that the kernel expects. There are two versions of the code to do that: one is using a DelayModel companion object and the other does not. The DelayModel is an module that mimics latency and initiation interval for any combinational block. Again, this is useful in early performance modeling and exploration. 10 and 2 correspond to the latency and initiation interval respectively.
Another new companion object used in both of these lines is DecoupledStage. This is an easy way to register valid and data of any output of DecoupledIO type. We also provide MooreStage that also registers the ready signal. Note that the MooreStage requires an extra register on the datapath and thus has area overhead compared to the DecoupledStage. 

The last three lines just connect request ports of load/store units to the primary IOs of the VecAddNoConfig module.

## Chisel integration flow 
In order to streamline integration, we provide two helper classes: ```HldAcceleratorIO``` and ```HldAcceleratorWrapper```. The first class provides the IO ports that will help with integration later. It is based on Chisel types from AccioTypes.scala. We recommend the top accelerator module (like VectorAddTop) to derive from the HldAcceleratorIO. The second class can wrap a module that has the HldAcceleratorIO interface to the interface that conforms with the HLD integration methodology. Here's how it it used:

```scala
object VecAddGen extends App {
  import HldAccParams._
  chisel3.Driver.execute(args, () => new HldAcceleratorWrapper(()=>new VectorAddTop(UInt(32.W), 16)))
}
```
Here you also see ```HldAccParams``` being imported. That ensures that the architecture parameters like cache line width and tag width are also correct. 
Shell command ```sbt run``` will generate HldAcceleratorWrapper.v file that can be now integrated in the rest of HLD flow.

For VectorAdd example, see RTL integration files in vectoradd/hld/rtl. ```vectoradd_acc_rtl.v``` is another wrapper that just renames Chisel port names and reset polarity. This file can be reused as is for other Chisel designs that are generated using ```HldAcceleratorWrapper```. The module name only may need to change. This module name should match the module name inside ```hld_defines.vh``` file that is located next to ```vectoradd_acc_rtl.v```. See more on ```hld_defines.vh``` [here](https://github.com/intel/rapid-design-methods-for-developing-hardware-accelerators/wiki/CCIP-Integration)

## ASE simulation
Here's an example of the vlog_files.list file needed for ASE simulation of the vectoradd design. 
```
-F /nfs/site/disks/scl.work.38/ppt/aayupov/systemc/atd_fpga_app-qa_bblocks/BBB_cci_mpf/hw/sim/cci_mpf_sim_addenda.txt

-F /nfs/site/disks/scl.work.38/ppt/aayupov/systemc/hld_fpga-sysc/rtl/5.0.3/ase_rtl_common_files.txt

+incdir+/nfs/site/disks/scl.work.38/ppt/aayupov/systemc/hld_fpga-sysc/chisel/vectoradd/hld/rtl

/nfs/site/disks/scl.work.38/ppt/aayupov/systemc/hld_fpga-sysc/chisel/vectoradd/HldAcceleratorWrapper.v
/nfs/site/disks/scl.work.38/ppt/aayupov/systemc/hld_fpga-sysc/chisel/vectoradd/hld/rtl/vectoradd_acc_rtl.v

```
## SW code
SW host code for Chisel accelerator follows the same methodology as in the SystemC-based methodology. See vectoradd/hld/sw/vectoradd.cpp for the vectoradd example. In order to compile it, please make sure you set HLD_ROOT.


