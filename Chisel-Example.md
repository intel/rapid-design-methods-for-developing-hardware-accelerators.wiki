We provide an alternative to SystemC-based hardware creation flow which is Chisel-based (see what Chisel is [here](https://github.com/freechipsproject/chisel3)). SW, ASE, Quartus and integration flows can be reused from the original flow. All components that we provide use valid/ready handshake that is abstracted away by Chisel's DecoupledIO class.

## Chisel HW library
0) Common types - AccioTypes.scala inside accio src directory
1) Load/store units - AccIn.scala, AccOut.scala inside accio src directory
2) Memory arbiter - MemArbiter inside accio src directory
3) Type packer/unpacker - TypeRepacker.scala inside accio src directory
4) Sdf actor - SDFActor.scala inside dataflow-building-blocks src directory

### Load/store units
AccIn can be used to support multiple cacheline-level read burst requests to memory. They handle buffering for outstanding requests and provide in-order responses to accelerator.
Ports with types ```AccMemBurstRdReq```, ```AccMemRdResp``` are to be used on accelerator side (see AccioTypes for details)
Ports with types ```MemRdReq```, ```MemRdResp``` are used on the memory side (see AccioTypes for details)

AccUserIn can be used to requests user objects (of type different than the cacheline). It supports parallel user data in responses. So one can use it to create a load unit to request, for example, 16 pixels (assuming Pixel is a user class) per response, by instantiating:

```new AccUserIn(new Pixel, 16, BUF_SIZE)```

Ports with types ```AccMemBurstRdReq```, ```AccMemUserRdResp``` are to be used on accelerator side (see AccioTypes for details)
Ports with types ```MemRdReq```, ```MemRdResp``` are used on the memory side (see AccioTypes for details)

AccOut is used to send cache-line based write requests to memory
Ports with types ```AccMemBurstWrReq```, ```AccMemBurstWrData``` are to be used on accelerator side (see AccioTypes for details)
Ports with types ```MemWrReq```, ```MemWrResp``` are used on the memory side (see AccioTypes for details)


### TypeRepacker
A generic component used to convert data of one type to data of another type while data is streaming through it. 
Only supports cases when data width of one type is divisible by data width of the other type. A common use of this component is to split a cacheline into objects of user type (including just reinterpretation of type if the data width of both types is the same). Similarly, it can be used to produce cachelines to write to memory while receiving user data on the input side. This is the reason we do not have AccUserOut, because a TypeRepacker chained with an AccOut achieves the goal.

## VectorAdd
To show how those components work together, we suggest you explore this example. Here's the definition of class ```VecAddNoConfig``` from file VectorAdd.scala inside dataflow-building-blocks folder:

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

