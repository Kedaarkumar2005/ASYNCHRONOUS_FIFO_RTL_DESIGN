# Asynchronous FIFO (8 x 8) using Verilog HDL

8-deep x 8-bit asynchronous FIFO in Verilog HDL with independent write/read clocks, two-flop pointer synchronizers and full/empty detection, verified by waveform simulation in Xilinx Vivado.

## Overview
This project implements an asynchronous FIFO that transfers data between two independent clock domains. The write side runs on `wclk` and the read side runs on `rclk`. Each side's pointer is passed to the other clock domain through a two-flop synchronizer, which is used to generate the `full` and `empty` flags.

## Specifications
| Parameter | Value |
|---|---|
| Data width | 8 bits |
| Depth | 8 locations |
| Write clock (`wclk`) | 10 ns period in the testbench (100 MHz) |
| Read clock (`rclk`) | 20 ns period in the testbench (50 MHz) |
| Reset | Active-high asynchronous reset |
| Pointers | 4-bit read and write pointers (3 address bits + 1 wrap-around bit) |
| Synchronization | Two-flop synchronizer for each pointer |

## Ports
| Port | Direction | Description |
|---|---|---|
| `wclk` | input | Write clock |
| `rclk` | input | Read clock |
| `rst` | input | Asynchronous reset |
| `w` | input | Write enable |
| `r` | input | Read enable |
| `din[7:0]` | input | Data to write |
| `dout[7:0]` | output | Data read from the FIFO |
| `full` | output | High when the FIFO has no free location |
| `empty` | output | High when the FIFO has no data |

## How It Works
- **Write side (`wclk`):** when `w` is high and the FIFO is not full, `din` is stored at the write pointer location and the write pointer increments.
- **Read side (`rclk`):** when `r` is high and the FIFO is not empty, the data at the read pointer location is sent to `dout` and the read pointer increments.
- **Clock-domain crossing:** the write pointer is passed through two flip-flops in the read clock domain, and the read pointer is passed through two flip-flops in the write clock domain, to reduce metastability.
- **Full flag:** generated in the write domain by comparing the write pointer with the synchronized read pointer (lower 3 bits equal, MSB different).
- **Empty flag:** generated in the read domain by comparing the synchronized write pointer with the read pointer.

## Repository Structure
```
ASYNCHRONOUS_FIFO_RTL_DESIGN/
├── RTL_CODE/                              # Asynchronous FIFO design
├── TEST_BENCH/                            # Testbench
├── ASYNCHRONOUS-FIFO-WAVE FORM.png        # Simulation waveform
└── README.md
```

## Verification
The testbench uses two different clocks (`wclk` = 10 ns, `rclk` = 20 ns), applies reset, writes 8 random data values on `wclk`, and then reads the data back on `rclk`.

**Result:** In the waveform, `full` goes high after the 8 writes, and `empty` goes low only after the write pointer has crossed into the read domain (synchronizer delay). `dout` returns the data in the same order it was written (24, 81, 09, 63, 0d, 8d, 65, 12), confirming correct first-in-first-out behavior across the two clock domains, and `empty` goes high again after the last read.

![Asynchronous FIFO Waveform](ASYNCHRONOUS-FIFO-WAVE%20FORM.png)

## Tools
- Verilog HDL
- Xilinx Vivado (simulation)

## Future Improvements
- Use Gray-code pointers before synchronization to make the clock-domain crossing safer
- Add a self-checking testbench with automatic pass/fail comparison
- Test other clock ratios and simultaneous read/write
- Remove the simulation delay (`#1`) from the read block to make the design fully synthesizable

## Author
**Doradla Venkata Kedaar Kumar**
B.Tech in Electronics and Communication Engineering
RTL Design and Verification
[LinkedIn](https://www.linkedin.com/in/doradla-venkata-kedaar-kumar)
