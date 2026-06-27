# M68k FPGA Microcomputer

A complete **Motorola 68000 (M68k) microcomputer system** built on an Intel/Altera
**DE1-SoC** development board (Cyclone V `5CSEMA5F31C6`). The design brings up a
68000-compatible soft-core CPU and surrounds it with a full set of memory
controllers, caches, peripherals and a debug monitor — a from-the-ground-up
system-on-FPGA covering CPU integration, the memory hierarchy, bus arbitration
and I/O.

> University digital-systems / computer-architecture coursework, built as a **team
> project**. See [Acknowledgements](#acknowledgements) for credits and the
> third-party open cores integrated into the design.

---

## Highlights

- **68000 CPU integration** — boots the [TG68](#acknowledgements) 68000-compatible
  soft core with full bus interface (DTACK generation, address/data muxing,
  interrupt priority encoding, address & trace exception handling).
- **Memory hierarchy** — on-chip RAM/ROM, external **SRAM** and **DRAM**
  controllers, plus hand-built **direct-mapped** and **set-associative** cache
  controllers (tag/valid-bit storage, hit/miss logic).
- **DMA & bus arbitration** — DMA controller with CPU/DMA bus multiplexing and
  bus-request/grant logic.
- **Peripherals** — 6850 ACIA UART (with baud-rate generator), I²C master,
  SPI master + Flash interface, CAN bus controller, timer, hardware interrupts.
- **Graphics & display** — 800×480 VGA controller, character/graphics LCD
  controllers, colour-palette dual-port RAM and frame buffer.
- **Software stack** — a 68000 **debug monitor**, user programs (C + 68k
  assembly), and an S-Record → MIF converter for loading code into FPGA memory.

## System Architecture

```
                 ┌──────────────────────────────────────────────┐
                 │                  M68k System                  │
                 │                                               │
   Clock/PLL ───►│   ┌─────────┐      ┌───────────────────────┐  │
                 │   │  TG68   │◄────►│  Address decode /      │  │
                 │   │  CPU    │      │  DTACK / IRQ encoder   │  │
                 │   └────┬────┘      └───────────┬───────────┘  │
                 │        │  system bus           │              │
                 │   ┌────┴───────────────────────┴──────────┐   │
                 │   │   Cache (direct-mapped / set-assoc.)   │   │
                 │   └───┬───────────┬───────────┬───────────┘   │
                 │       │           │           │               │
                 │  ┌────┴───┐  ┌────┴────┐  ┌───┴────┐          │
                 │  │ SRAM   │  │  DRAM   │  │ On-chip │          │
                 │  │ ctrl   │  │  ctrl   │  │ RAM/ROM │          │
                 │  └────────┘  └─────────┘  └────────┘          │
                 │                                               │
                 │  Peripherals:  ACIA/UART · I²C · SPI/Flash ·  │
                 │  CAN · Timer · DMA · VGA · LCD · GPIO          │
                 └──────────────────────────────────────────────┘
```

## Tech Stack

| Area            | Tools / Languages                                        |
| --------------- | -------------------------------------------------------- |
| HDL             | VHDL, Verilog, SystemVerilog, schematic (BDF)            |
| FPGA toolchain  | Intel/Altera **Quartus Prime**, ModelSim                 |
| Target hardware | Terasic **DE1-SoC** — Cyclone V `5CSEMA5F31C6`            |
| CPU software    | Motorola 68000 assembly, C (IDE68k toolchain)            |
| Constraints     | Synopsys `.sdc` timing constraints                       |

## Repository Layout

```
.
├── *.vhd / *.v / *.sv      HDL sources (CPU glue, controllers, peripherals)
├── *.bdf / *.bsf           Quartus schematic sheets & symbols (top level)
├── MC68K.qpf / MC68K.qsf   Quartus project & settings (top entity: MC68K)
├── M68k.sdc                Timing constraints
├── *.mif / *.hex           Memory initialisation (ROM / palette / monitor)
├── src_412/                Lab modules (the team's incremental work)
│   ├── lab1/   SRAM 32K decoder
│   ├── lab2/   DRAM controller + SystemVerilog testbench
│   ├── lab3/   I²C / SPI bus decoders
│   ├── lab5/   I²C master controller
│   └── lab6b/  CAN bus controller
└── Programs/
    ├── DebugMonitorCode/          68k debug monitor (asm + C)
    └── SRecord_to_MIF_Converter/  S-Record → MIF utility
```

> Build artefacts (Quartus `db/`, `simulation/`, reports, `.sof`/`.pof`
> bitstreams) and bundled third-party tools are intentionally excluded via
> `.gitignore` to keep the repository to its source files.

## Building & Running

1. Install **Quartus Prime** (Lite is sufficient for the Cyclone V part).
2. Open `MC68K.qpf`.
3. Compile the top-level entity `MC68K`.
4. Program the DE1-SoC over JTAG (`MC68K.sof`) or to flash (`output_file.jic`).
5. Load 68000 programs into memory using the S-Record → MIF converter in
   `Programs/`, or interact with the running system over the UART using the
   debug monitor.

## Acknowledgements

This was a **team / coursework project**; credit is shared with my teammates who
collaborated on the design and lab exercises.

The system **integrates the following third-party open cores**, with the team's
own work focused on system integration, the memory & cache controllers, address
decoding, bus arbitration and the lab modules:

- **TG68** — open-source 68000-compatible soft-core CPU.
- **OpenCores** I²C master, SPI (`simple_spi`) and CAN controllers.
- **IDE68k** — third-party 68000 assembler / IDE used for the software toolchain.

All trademarks (Motorola, Intel/Altera, Terasic) belong to their respective owners.
