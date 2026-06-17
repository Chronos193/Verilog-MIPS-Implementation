# Custom 32-Bit RISC Processor & Hardware-Software Co-Design System

It is a custom 32-bit MIPS-like processor designed in Verilog and integrated with a Memory module. This project showcases a complete system-on-chip (SoC) style architecture, including a custom processor core, memory hierarchy, system call controllers, performance monitoring counters, and host-processor communication.

---

## Key Features

* **Custom RISC Core:** Multi-cycle Finite State Machine (FSM) executing instructions in synchronous stages (`FETCH`, `EXECUTE`, `WRITEBACK`).
* **Sub-ISA Support:** MIPS-based instruction subset including R-Type (ADD, SUB, AND, OR, XOR, NOR, SLT, SLTU, shift operations), I-Type (ADDI, ANDI, ORI, XORI, SLTI, SLTIU), and J-Type (J, JAL, JR, JALR).
* **Hardware-Software Integration:**
  * **Interactive Keyboard Input (`SYS_read`):** Hardware stalls in a wait-state (`STATE_WAIT_INPUT`) asserting a flag, while the embedded C firmware retrieves console inputs (`scanf`) and pulses acknowledgment registers to resume CPU execution.
  * **Dynamic Output Buffering (`SYS_write`):** A 4-word output buffer triggers hardware-controlled CPU stalls (`io_stall`) when full, allowing the host CPU to fetch data over Memory-Mapped registers before clearing the stall.
* **Performance Instrumentation:** On-chip cycle counters monitoring total run-time vs. active computation cycles, facilitating accurate Cycles Per Instruction (CPI) benchmarking.
* **Full Verification Setup:** A Verilog testbench simulating real-time environment inputs and a C driver targeting Xilinx.

---

## Repository Structure

| File | Description |
|---|---|
| **[defs.vh](defs.vh)** | Global macros, instruction opcodes, ALU function codes, and system call constants. |
| **[Processor.v](Processor.v)** | The main CPU core. Contains the datapath, pipeline-like registers, register file/ALU connections, and the multi-cycle FSM control logic. |
| **[ALU.v](ALU.v)** | The Arithmetic Logic Unit. Implements operations and computes branch targets / decisions. |
| **[RegisterFile.v](RegisterFile.v)** | A 32-word $\times$ 32-bit register file with synchronous write-on-negative-edge logic. |
| **[Memory.v](Memory.v)** | Synthesizable single-port memory block containing 256 words of addressable space. |
| **[Computer.v](Computer.v)** | The top-level system wrapper. Integrates the processor, memory, program loader, and cycle counters. |
| **[Test.v](Test.v)** | Verilog testbench simulating the environment, handling keyboard inputs, and monitoring output registers. |
| **[main.c](main.c)** | Embedded C software driver targeting an on-FPGA soft-core processor (e.g., Xilinx MicroBlaze) to interface with the CPU IP. |

---

## Hardware-Software Interface (Register Map)

The top-level `Computer` IP exposes control registers mapped to the host CPU's memory space. In **[main.c](main.c)**, the registers are accessed via the following offset-based memory mapped interfaces:

| Offset | Register/Signal Name | Direction | Description |
|---|---|---|---|
| `base_addr` | `reset` | Write | Resets the processor state machine and program counter. |
| `base_addr + 1` | `ins_addr` | Write | Target memory address to write instruction words. |
| `base_addr + 2` | `ins` | Write | 32-bit instruction machine code word. |
| `base_addr + 3` | `done_storing` | Write | Signals the CPU to switch memory access to read mode and begin execution. |
| `base_addr + 4` | `done_copying_io_regs`| Write | Acknowledges that the host CPU has read the printed data, clearing the print stall. |
| `base_addr + 5` | `input_value` | Write | Feeds retrieved console input into the CPU's datapath. |
| `base_addr + 6` | `input_value_valid` | Write | Pulsed by host to signal that `input_value` is ready. |
| `base_addr + 7` | `done` | Read | Signals that the processor hit a `SYS_exit` and halted. |
| `base_addr + 8-11` | `io_reg[0-3]` | Read | Buffered output registers holding printed data. |
| `base_addr + 12` | `total_cycles` | Read | Internal counter tracking total elapsed clock cycles. |
| `base_addr + 13` | `proc_cycles` | Read | Internal counter tracking active execution cycles (excludes stalls). |
| `base_addr + 14` | `flush_io_regs` | Read | Flag indicating that the print output buffer is full. |
| `base_addr + 15` | `print_count` | Read | Number of valid outputs sitting in the buffer. |
| `base_addr + 16` | `waiting_for_input` | Read | Flag indicating the CPU is stalled waiting for external user input. |

---

## Running the Simulations

### Verilog Simulation (RTL Verification)
You can compile and run the testbench `Test.v` in Vivado or Icarus Verilog. The testbench simulates the execution of a simple assembly program:
$$\text{Input } x \rightarrow \text{Input } y \rightarrow z = x + y \rightarrow \text{Print } z \rightarrow \text{Exit}$$

**Compile and Run Example (using Icarus Verilog):**
```bash
iverilog -o sim_test Computer.v Processor.v ALU.v RegisterFile.v Memory.v Test.v
vvp sim_test
```

### Hardware Deployment (Xilinx Vivado/Vitis)
1. Package the Verilog files as a **Custom IP block** inside Vivado IP Catalog.
2. Wire the IP to your main system bus (AXI-Lite or GPIO) connected to your processor system (e.g. Zynq ARM).
3. Export the hardware design (`.xsa`) to Xilinx Vitis/SDK.
4. Add **[main.c](main.c)** to your workspace and configure `YOUR_IP_BASE_ADDR` to match the hardware offset defined in `xparameters.h`.
5. Run the application to execute the interactive loop algorithm program mapped inside the C file.
