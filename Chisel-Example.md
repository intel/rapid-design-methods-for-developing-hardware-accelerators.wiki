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

## VectorAdd

