# SystemVerilog vs Verilog
## assignments: always vs assign
## Sensitivity list
## SystemVerilog always types
While in Verilog, always assignments types are determined using the sensitive list & the Block/Non-Blocking assignment,  
in SystemVerilog we use dedicated always_\<*\> blocks to enforce correctness:
- always_comb
Is equivalent to Verilog ```always @*``` 
Any combinatoric error such as "inferred latch", "combinatoric loop" etc. will be reported in compilation.
- always_ff
Is equivalent to Verilog ```always @(posedge clk)``` 
This will also enforce the correct usage of "Non-Blocking" assignment within the logic
```systemverilog
         always_ff @(posedge clk) begin  \
            if (rst) q <='0;             \
            else     q <= in;            \
         end
```

Is equivalent to Verilog ```always @(posedge clk)``` 
- always_latch


## reg, wire, logic
## systemverilog typedef:
- enum
- struct
- union

# Blocking vs Non-Blocking assignment


# multiple dimensional arrays
## Packed vs Unpacked

# Coding Style
## signal decliration
- implicit decliration & decliration type
- Module IO


## Naming convention
- Module
- signal
- instance
- parameters
- typedef
- Pipe staging
- Clock Domain

# define, Parameter, localparam, pvalue, Package, `include
### `include
#### Guarding macros
#### `Define
### macros
### Parameter, localparam, Package
###
value

# module, function, macro

# common examples:
### Mux
There are many ways to write a mux in 
### Counter

### State-Machine
Guidelines:
- Use an Enumurate value for the state
- Have a simple Flip-Flopto sample the state.  
Example:
```systemverilog
`RST_VAL_DFF(state, next_sate, clk, rst, IDLE)
```
- in an 'always_comb' block, calculate the next_state as a function of the current state + other condition.  
  - Use a ```unique casez```
  - May use ```priority casez``` if appropriate)
  - Make sure to have a default value
  - 
```systemverilog
//==========================
// The state Machine:
//==========================
always_comb begin
next_state = state;
unique casez (state)
    IDLE: begin
        if( condition == CONIDITION_MET) begin
            next_state = FISRT_STATE;
        end // if
    end // IDLE
...
    default: begin
            next_state = state;
    end
endcase // casez
end // always_comb
```
See the example of traffic_light state_machine
https://github.com/amichai-bd/riscv_manycore_mesh_fpga/discussions/27


### Find_First

### Shift register

### Register-File

### Pipe-Line




# Clock domain crossing
## Two flip-flop synchronizer
## Single bit — synchronizer with feedback acknowledge
## gfifo
## MCP: Multi-Cycle-Path
## PLL

# async vs sync Flop Reset

# Compilation, Elaboration & Simulation
## Compilation

## Elabortion

## Simulation

