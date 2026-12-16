# RISC-V ABI Lab: Mixing C and Assembly from Compilation to PicoRV32 Simulation

In this project, a C program hands two values to a hand-written RISC-V assembly routine, which adds a series of numbers and returns the total. The program is first checked on the **Spike** ISA simulator and then run on a **PicoRV32** CPU simulated in Verilog.

**Flow:** C + Assembly → RISC-V GCC → Spike → objdump → Hex firmware → PicoRV32

## Contents
- [Project Goals](#project-goals)
- [Getting Started](#getting-started)
- [Background Concepts](#background-concepts)
- [The Program](#the-program)
- [Running on Spike](#running-on-spike)
- [Looking at the Machine Code](#looking-at-the-machine-code)
- [Running on PicoRV32](#running-on-picorv32)
- [Output Summary](#output-summary)
- [Common Errors and Fixes](#common-errors-and-fixes)
- [Folder Layout](#folder-layout)
- [What I Learned](#what-i-learned)
- [References](#references)

---

## Project Goals
- See how the **Application Binary Interface (ABI)** connects software to hardware.
- Get familiar with the registers `x0`–`x31` and their ABI names.
- Call an assembly function from C using the standard calling convention.
- Verify the same logic on a simulator and on a Verilog CPU core.

---

## Tools Required

### Tools used

| Tool | Role in this project |
|------|----------------------|
| Ubuntu on VirtualBox | Working environment |
| `riscv64-unknown-elf-gcc` | Builds the C and assembly sources |
| `riscv64-unknown-elf-objdump` | Shows the generated instructions |
| `spike` and `pk` | Simulate the ISA and provide a proxy kernel |
| `iverilog` and `vvp` | Compile and run the Verilog simulation |
| `picorv32.v` | RISC-V CPU core |
| `vim` / Leafpad | Code editing |

### Getting the lab files
```bash
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
ls -ltr
```

<img width="1383" height="886" alt="Screenshot 2026-12-13 192601" src="https://github.com/user-attachments/assets/5b036d50-3792-4ad7-b15d-8fb82ae46f8a?raw=true" />

<img width="1390" height="852" alt="Screenshot 2026-12-13 191317" src="https://github.com/user-attachments/assets/2120fae1-b060-443d-8c06-2881838ab3b2?raw=true" />

---

## Concepts

### What the ABI does
An ABI is the set of rules that lets compiled code work with the processor and operating system. It settles:
- which registers carry arguments and return values,
- which registers must be preserved by the caller or the callee,
- how the stack is organised,
- how system calls are requested.

<img width="1825" height="1065" alt="Screenshot 2026-12-13 230547" src="https://github.com/user-attachments/assets/20f4649d-6101-473c-acdc-06dafd4447fc?raw=true" />

<img width="1011" height="660" alt="Screenshot 2026-12-13 230606" src="https://github.com/user-attachments/assets/2918576e-f780-4f03-9b99-25054134d6ac?raw=true" />

A program passes through several layers before reaching the hardware:

`Application → Standard libraries → Operating system → ISA → RTL hardware`

<img width="1247" height="692" alt="Screenshot 2026-12-13 230647" src="https://github.com/user-attachments/assets/e0231a1d-5811-4d71-978b-b8e289c21aad?raw=true" />

### Register and ABI Names
RISC-V has 32 integer registers. Each is 32 bits wide in RV32 and 64 bits wide in RV64 (this width is called **XLEN**). A 5-bit field is enough to select any one of them.

| ABI name | Register | Purpose | Preserved by |
|----------|----------|---------|--------------|
| `zero` | x0 | Always reads as 0 | - |
| `ra` | x1 | Return address | Caller |
| `sp` | x2 | Stack pointer | Callee |
| `gp`, `tp` | x3, x4 | Global and thread pointers | - |
| `t0`–`t2` | x5–x7 | Temporary values | Caller |
| `s0`/`fp`, `s1` | x8, x9 | Saved registers (s0 can be the frame pointer) | Callee |
| `a0`–`a1` | x10–x11 | Arguments and return values | Caller |
| `a2`–`a7` | x12–x17 | More arguments | Caller |
| `s2`–`s11` | x18–x27 | Saved registers | Callee |
| `t3`–`t6` | x28–x31 | Temporary values | Caller |

<img width="1860" height="1078" alt="Screenshot 2026-12-13 231116" src="https://github.com/user-attachments/assets/9f5d5048-8c4f-4de7-9f32-bf2f823b97d7?raw=true" />

<img width="1102" height="721" alt="Screenshot 2026-12-13 230730" src="https://github.com/user-attachments/assets/f5603e08-77ee-45f7-b2e8-68a54b5fc647?raw=true" />

### Instruction encoding
Three instructions show three different formats:

| Instruction | Type | Meaning | Fields (MSB to LSB) |
|-------------|------|---------|---------------------|
| `ld x8, 16(x23)` | I | Load a doubleword from `x23 + 16` into `x8` | imm[11:0], rs1, funct3, rd, opcode |
| `add x8, x24, x8` | R | Add `x24` and `x8`, store in `x8` | funct7, rs2, rs1, funct3, rd, opcode |
| `sd x8, 8(x23)` | S | Store `x8` at `x23 + 8` | imm[11:5], rs2, rs1, funct3, imm[4:0], opcode |

<img width="1813" height="1076" alt="Screenshot 2026-12-13 230923" src="https://github.com/user-attachments/assets/80f23984-44fa-4f14-8a8d-5cd938c84720?raw=true" />

<img width="1610" height="912" alt="Screenshot 2026-12-13 230906" src="https://github.com/user-attachments/assets/5b19c5f0-a980-4a09-a6d1-8644a597870f?raw=true" />

<img width="1677" height="1073" alt="Screenshot 2026-12-13 231018" src="https://github.com/user-attachments/assets/a0ecd67c-327a-4552-a993-7f40f6763fb7?raw=true" />

<img width="1805" height="1077" alt="Screenshot 2026-12-13 231055" src="https://github.com/user-attachments/assets/1a6a383c-fe11-44be-8de9-db83c97062b9?raw=true" />

<img width="1731" height="1071" alt="Screenshot 2026-12-13 230812" src="https://github.com/user-attachments/assets/9d2e6ccb-6c42-4a35-b45b-efc83e0f631b?raw=true" />

---

## The Program

`main()` places two arguments in `a0` and `a1`, calls `load`, and reads the answer back from `a0`.

<img width="992" height="597" alt="Screenshot 2026-12-13 231219" src="https://github.com/user-attachments/assets/65c4cc1e-a86a-4596-81fe-554a2ed4e2a4?raw=true" />

### C side: `1to9_custom.c`
```c
#include <stdio.h>

extern int load(int x, int y);

int main() {
    int result = 0;
    int count = 9;
    result = load(0x0, count + 1);
    printf("Sum of number from 1 to %d is %d\n", count, result);
}
```

<img width="1406" height="860" alt="Screenshot 2026-12-13 190811" src="https://github.com/user-attachments/assets/8f5d17a3-9911-4e54-a06a-c353ec842a26?raw=true" />

<img width="1338" height="840" alt="Screenshot 2026-12-13 193321" src="https://github.com/user-attachments/assets/71cb03b3-889d-46fd-8e1d-63c04db7e0ec?raw=true" />

### Assembly side: `load.S`
```asm
.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero   # a4 = running sum, starts at 0
    add  a2, a0, a1     # a2 = loop limit (10)
    add  a3, a0, zero   # a3 = counter, starts at 0
loop:
    add  a4, a3, a4     # add counter to sum
    addi a3, a3, 1      # next number
    blt  a3, a2, loop   # repeat while counter < limit
    add  a0, a4, zero   # return the sum in a0
    ret
```

<img width="1365" height="855" alt="Screenshot 2026-12-13 191114" src="https://github.com/user-attachments/assets/23f412cc-2f37-415a-ad5d-6df918db61a0?raw=true" />

<img width="1387" height="897" alt="Screenshot 2026-12-13 192751" src="https://github.com/user-attachments/assets/632ba444-9016-4156-bed0-9cc004d203c8?raw=true" />

### How the loop works
1. `main` passes `a0 = 0` and `a1 = 10`.
2. The routine clears the sum and counter, and sets the limit to 10.
3. It adds the counter to the sum, then increases the counter by 1.
4. It repeats step 3 while the counter is below the limit.
5. It copies the sum into `a0` and returns.

<img width="1636" height="1073" alt="Screenshot 2026-12-13 231235" src="https://github.com/user-attachments/assets/cd223ded-0b8e-47d1-9886-2ac41e12a025?raw=true" />

---

## Running on Spike

Build both files together for 64-bit RISC-V:
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

Run the result:
```bash
spike pk 1to9_custom.o
```

Expected output:
```
bbl loader
Sum of number from 1 to 9 is 45
```

<img width="1361" height="787" alt="Screenshot 2026-12-13 192013" src="https://github.com/user-attachments/assets/ff4185a4-5082-47c4-9d5c-41934ce51cc5?raw=true" />

---

## Looking at the Machine Code

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

The listing contains `_start`, `register_fini`, `main` and `load`. It lets you compare the hand-written routine with the instructions the compiler produced, such as `li`, `sd`, `jal`, `ld` and `ret`.

---

## Running on PicoRV32

Here the CPU is itself a Verilog design. The compiled program is converted to hex, loaded into the testbench memory and executed by the core.

### The core
PicoRV32 is a compact 32-bit RISC-V core written by Claire Wolf.

<img width="1417" height="887" alt="Screenshot 2026-12-13 193857" src="https://github.com/user-attachments/assets/afea375f-2cae-49de-a7b9-42ab2b37a241?raw=true" />

### The testbench
It produces the clock and reset, instantiates `picorv32` and fills memory with the firmware:
```verilog
reg [31:0] memory [0:MEM_SIZE/4-1];
initial $readmemh("firmware32.hex", memory);
```

<img width="1402" height="863" alt="Screenshot 2026-12-13 192736" src="https://github.com/user-attachments/assets/36ee5300-7622-4473-87c0-cf23642c308a?raw=true" />

<img width="1391" height="851" alt="Screenshot 2026-12-13 193832" src="https://github.com/user-attachments/assets/db6ac2dd-bdd4-4c84-9353-40e595e00b09?raw=true" />

<img width="1417" height="887" alt="Screenshot 2026-12-13 193857" src="https://github.com/user-attachments/assets/8660c42e-f3e7-47ce-831f-8c98e6643b68?raw=true" />

### Build and simulate
The script uses these supporting files: `start.S`, `riscv.ld`, `syscalls.c` and `hex8tohex32.py`.

```bash
chmod +x rv32im.sh
./rv32im.sh
```

Its main steps, targeting **RV32IM**:
```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.S
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o syscalls.o syscalls.c
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -Wl,--gc-sections -o firmware.elf load.o 1to9_custom.o syscalls.o -T riscv.ld -lstdc++
riscv64-unknown-elf-objcopy -O verilog firmware.elf firmware.hex
python3 hex8tohex32.py firmware.hex > firmware32.hex
iverilog -o testbench.vvp testbench.v picorv32.v
vvp -N testbench.vvp
```

<img width="1347" height="832" alt="Screenshot 2026-12-13 192858" src="https://github.com/user-attachments/assets/2934eb85-65c2-4243-b8fb-38c0d0f81d2e?raw=true" />

<img width="1358" height="842" alt="Screenshot 2026-12-13 193950" src="https://github.com/user-attachments/assets/e5b39819-423f-4e2d-8964-c3615f172909?raw=true" />

### Generated firmware

<img width="1346" height="846" alt="Screenshot 2026-12-13 193732" src="https://github.com/user-attachments/assets/ec156119-37c2-40d6-98a8-101a73b3d88c?raw=true" />

<img width="1366" height="841" alt="Screenshot 2026-12-13 193755" src="https://github.com/user-attachments/assets/9cfae85b-feca-4ac1-bc6b-6484ee7d0e2c?raw=true" />

---

## Output Summary

| Platform | `count` | Printed result |
|----------|---------|----------------|
| Spike (RV64) | 9 | `Sum of number from 1 to 9 is 45` |
| PicoRV32 | 2 | `Sum of number from 1 to 2 is 3` |
| PicoRV32 | 3 | `Sum of number from 1 to 3 is 6` |
| PicoRV32 | 9 | `Sum of number from 1 to 9 is 45` |

The `TRAP` message at the end of the PicoRV32 run is the normal way this testbench finishes.

<img width="1917" height="1016" alt="Screenshot 2026-12-15 200420" src="https://github.com/user-attachments/assets/edd01bd8-6f64-43f3-bd6d-201d6ebabd80?raw=true" />

---

## Common Errors and Fixes

| What you see | Why | What to do |
|--------------|-----|------------|
| `1to9_custom: No such file or directory` | The file name differs from the one built | Run `1to9_custom.o` |
| `illegal operands "add a4,a0,zero//..."` | A long comment wrapped onto the next line | Keep comments on one line and use `#` |
| `end of file not at end of a line` | The last newline is missing | `echo >> load.S` |
| Sum is incorrect | The loop limit was not updated with `count` | Pass `count + 1` to `load()` |

<img width="1361" height="787" alt="Screenshot 2026-12-13 192013" src="https://github.com/user-attachments/assets/5330da47-9ae5-47f4-ad5a-67f255e251a5?raw=true" />

---

## Folder Layout
```
.
├── README.md
├── images/
├── labs/
│   ├── 1to9_custom.c
│   ├── load.S
│   ├── testbench.v
│   ├── picorv32.v
│   ├── rv32im.sh
│   ├── start.S
│   ├── riscv.ld
│   ├── syscalls.c
│   └── hex8tohex32.py
└── docs/
```

---

## What I Learned
- The ABI fixes how registers are used, so C and assembly can work together.
- A function receives arguments in `a0`–`a7` and returns its result in `a0`.
- Spike is a quick way to check a program before moving to hardware simulation.
- With a hex file and a testbench, the same C logic runs on a Verilog CPU.

---

## References
- [RISC-V specifications](https://riscv.org/technical/specifications/)
- [RISC-V ELF psABI](https://github.com/riscv-non-isa/riscv-elf-psabi-doc)
- [PicoRV32](https://github.com/YosysHQ/picorv32)
- [Workshop collaterals](https://github.com/kunalg123/riscv_workshop_collaterals)
- [Spike](https://github.com/riscv-software-src/riscv-isa-sim)

---

## Author
**B. MADHULIKA**, B.Tech ECE
