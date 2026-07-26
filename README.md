# Digital IC IP Library

Open-source, synthesizable RTL building blocks for digital IC and FPGA design.

> Project status: Work in progress.  
> Each IP block documents its own verification and synthesis status.  
> A block must not be considered silicon-proven unless explicitly stated.

## Overview

This repository contains reusable digital design IP blocks written in
Verilog or SystemVerilog.

The project focuses on:

- Clear interface and timing contracts
- Parameterized and synthesizable RTL
- Self-checking testbenches
- Reproducible simulation
- Documented corner cases and design decisions
- Explicit verification and synthesis status

## IP Catalog

| IP block | Description | Language | Verification | Status |
|---|---|---|---|---|
| `rr_arbiter` | Parameterized equal-weight round-robin arbiter | SystemVerilog | Self-checking testbench | In development |
| `async_fifo` | Asynchronous FIFO with Gray-code CDC pointers | SystemVerilog | Planned | Planned |

## Repository Structure

```text
ip/<ip_name>/
├── README.md   # Specification, interface and limitations
├── rtl/        # Synthesizable RTL
├── tb/         # Testbench and test cases
├── formal/     # Formal properties, when available
└── docs/       # Diagrams and design notes
