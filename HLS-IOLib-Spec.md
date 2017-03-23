# HLS IO library

In this section, we list provided FIFO interfaces used at module (SystemC SC_MODULE) input/ouput level, channels that connect them, and FIFOs for interprocess communication (between SystemC SC_CTHREADs). There are two implementations for each class: one is a wrapper around TLM 1.0 implementation (for fast simulation) and the other is a wrapper around the HLS vendor implementations (for high-level synthesis). The selection between the two is done based USE_HLS define. If using our makefile `make USE_HLS=1` flag will enable the synthesizable channels, otherwise (and by default), the fast TLM version is used. We recommend testing designs with both options.

Most of the definitions are in file `$HLD_ROOT/common/ga_tlm_fifo.h`. 


## Module IOs
All module input/output interfaces implement put/get-like FIFO interface and that translates to a valid/ready protocol in RTL after synthesis.

Example:

```cpp
SC_MODULE(dut) {
  ga::tlm_fifo_in<int> in;
  ga::tlm_fifo_out<int> out;
...

  void proc() {
    ...
    int data = in.get();
    out.put(data+1);
    ...
  }

}
```

### `ga::tlm_fifo_in<PAYLOAD>`
Module input port with a payload type PAYLOAD. It implements the following interfaces:

Method | Description 
--- | --- 
`tlm_fifo_in()` | Empty constructor 
`tlm_fifo_in(const char *name)` | Constructor with name
`bool nb_get(PAYLOAD &data)` | Non-blocking (i.e. no `wait()` calls in method execution) get. Returns `true` if succesful
`bool nb_can_get()` | Returns `true` if there is data in the channel
`void get(PAYLOAD &data)` | Blocking (may have `wait()` calls in method execution) get. Will stall until data arrives.
`PAYLOAD get()` | An alternative signature to the blocking get method 
`void reset_get()` | Reset method that must be called in the reset section of a process where this input port is used
`void clk_rst(CLK_T clk, RST_T rst)` | Clock and reset binding method. It must be called in the constructor of a module where the input ports is used. `clk` and `rst` are module clock and reset inputs

### `ga::tlm_fifo_out<PAYLOAD>`
Module output port with a payload type PAYLOAD. It implements the following interfaces:

Method | Description 
--- | --- 
`tlm_fifo_out()` | Empty constructor 
`tlm_fifo_out(const char *name)` | Constructor with name
`bool nb_put( const PAYLOAD &t )` | Non-blocking (i.e. no `wait()` calls in method execution) put. Returns `true` if succesful
`bool nb_can_put()` | Returns `true` if the port can take data (i.e. channel has an empty slot)
`void put( const PAYLOAD &t )` | An alternative signature to the blocking put method 
`void reset_put()` | Reset method that must be called in the reset section of a process where this input port is used
`void clk_rst(CLK_T clk, RST_T rst)` | Clock and reset binding method. It must be called in the constructor of a module where the input ports is used. `clk` and `rst` are module clock and reset inputs

### `ga::tlm_fifo_hier_in<PAYLOAD>`
Module hierarchical input is used in hierarchical designs when one module instantiates another module and an input of the inner module has to be connected to a hierarchical input of the outer module (as opposed to tlm_fifo_out).

Method | Description 
--- | --- 
`tlm_fifo_hier_in()` | Empty constructor
`tlm_fifo_hier_in(const char *name)` | Constructor with name

### `ga::tlm_fifo_hier_out<PAYLOAD>`
Module hierarchical output is used in hierarchical designs when one module instantiates another module and an output of the inner module has to be connected to a hierarchical output of the outer module (as opposed to tlm_fifo_out).

Method | Description 
--- | --- 
`tlm_fifo_hier_out()` | Empty constructor
`tlm_fifo_hier_out(const char *name)` | Constructor with name

## Inter-module channel
### `ga::tlm_fifo<typename PAYLOAD, unsigned int SIZE=2>`
If top module instantiates two inner modules, to connect an input of one inner module to an output of the other inner module, use `tlm_fifo` channel. Note: even though there is a SIZE parameter it is only affecting TLM implementation and the value of 2 is a default value. In synthesis this FIFO will translate into three component signal, valid/ready/data with no storage.

Method | Description 
--- | --- 
`tlm_fifo()` | Empty constructor
`tlm_fifo(const char *name)` | Constructor with name

## Inter-process FIFO
### `ga::ga_storage_fifo<typename PAYLOAD, unsigned int SIZE=2>`
This is a FIFO used to communicate between two processes of one module. It is implemented as a hardware FIFO with a circular buffer and read/write pointers. Parameter SIZE specified the depth of the FIFO. FIFO support multiple puts and gets in the same cycle

Method | Description 
--- | --- 
`bool nb_can_get()` | Check if can get. Returns false if FIFO is empty 
`bool nb_can_put()` | Check if can put. Returns false if FIFO is full
`PAYLOAD get()` | Blocking get (may stall for multiple cycles). Returns data after succesful get.
`bool nb_get( PAYLOAD& d)` | Non-blocking get. If succesful, returns true and `d` is updated with data
`void reset_get()` | Reset method that must be called in the reset section of a process where this input port is used
`void put( const PAYLOAD& d)` | Blocking put (may stall for multiple cycles). 
`bool nb_put( const PAYLOAD& d)` | Non-blocking put. If succesful, returns true.
`void reset_put()` | Reset method that must be called in the reset section of a process where this input port is used
`bool nb_peek( PAYLOAD& d)` | Non-blocking peek. If succesful, returns true and updates `d` with data off the head of the FIFO. The data stays in the FIFO.
`bool nb_can_peek()` | Check if can peek. Returns false if FIFO is empty 
`bool is_full()` | Similar to nb_can_put but returns the state as of the beginning of the cycle (On contrary, nb_can_put can be used on delta cycles).
`bool is_empty()` | Similar to nb_can_get but returns the state as of the beginning of the cycle (On contrary, nb_can_get can be used on delta cycles).
`int num_items()` | The number of empty slots as of the beginning of the cycle.
`int size()` | Returns SIZE

