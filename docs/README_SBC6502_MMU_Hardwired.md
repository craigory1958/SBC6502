

# Single Board Computer for 6502 Microprocessors (SBC6502)

## <sub>[Overview](README_Overview.md) &nbsp;&nbsp;</sub> [SBC6502 Hardware](README_SBC6502.md) &nbsp;&nbsp; <sub>[Virtual Memory Kernel (VMK)](README_VMK.md)</sub>

## <sub>[Bus/Backplane](README_SBC6502_Backplane.md)</sub> &nbsp;&nbsp; <sub>[Processor](README_SBC6502_Processor.md)</sub> &nbsp;&nbsp; [Memory Management Unit (MMU)](README_SBC6502_MemoryManagementUnit.md) &nbsp;&nbsp; <sub>[Memory Map](README_SBC6502_MemoryMap.md)</sub>

## [Hardwired Configuration](README_SBC6502_MMU_Hardwired.md) &nbsp;&nbsp; <sub>[Dynamic Configuration](README_SBC6502_MMU_Dynamic.md)</sub>

<!--- MARKUP.INSERT.TEXT.START: ID=SBC6502.Header -->
***A lifelong learning experience ...***

---
<!--- MARKUP.INSERT.TEXT.STOP: ID=SBC6502.Header -->

<!--- MARKUP.INSERT.TEXT.START: ID=MMU.Reqs -->
Requirements of a Memory Management Unit (MMU) are:

*   Kernel/User Mode - Provide a protected sandbox for users processes.
*   Boot Mode - Provides an unprotected standard 64KB memory footprint during booting.
*   In the spirit of retro-computing, control logic will be implemented with Small Scale Integration (SSI) 7400 series ICs.  (We will not be using the 74610, 611, 612 or 631 ICs.)  However, LSI devices, FPLAs, and Arduinos may be used for complex functions such as video, mass storage and serial communication; objectives not within the scope of this project.
<!--- MARKUP.INSERT.TEXT.STOP: ID=MMU.Reqs -->

> Initial implementation will not be configurable.  It will have 1MB of physical memory, a fixed 1KB page size, and an 1KB segment lookup table supporting 16 processes.

* 16-bit processor address - 64KB memory
* 20-bit effective address - 1MB total physical memory
* 6-bit page segment ID - 64 segemnts per process [6 = 20 effective address bits - 16 processor address bits]
* 10-bit page segment size - 1KB segments size [10 = 16 processor address bits - 6 page segment ID bits]
* 10-bit segment address size - 1024 segments [10 = 20 effective address bits - 10 page segment size bits]
* 4-bit process ID - 128 processes (1 kernel and 127 users processes)
* 13-bit segment vector index - 8KB MSV Table size [13 = 7 process ID bits + 6 page segment ID bits]

```
Mode Register

    ┌─┬─────────────┐
    │7 6 5 4 3 2 1 0│
    └┬┴──────┬──────┘
     │       └────────┤ PID (7 bits)
     │
     └────────────────┤ ~Boot Mode (0 is enabled) / Address Translate Mode (1 is enanled)

```
#### The Mode Register enables/diables address translation and holds the current process ID.

```
Memory Segment Vector(s)

    ┌─┬─┬─┬─────────────────────────┐
    │5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0│
    └┬┴┬┴┬┴─────┴────────┬──────────┘
     │ │ │      │        └────────────┤ Segment Address Bits (10 bits)
     │ │ │      │
     │ │ │      └─────────────────────┤ not used in this example (3 bits)
     │ │ │
     │ │ └────────────────────────────┤ Segment Dirty
     │ │
     │ └──────────────────────────────┤ Write Enable
     │
     └────────────────────────────────┤ Vector Enable
```
#### Each MSV is 16-bits wide: 3 segment status bits, 10 Segment Address Bits, and 3 unused bits.

<!--- MARKUP.INSERT.TEXT.START: ID=MMU.Boot.Memory.Map -->
```
           ┌───────────────┐
    0x0000 │               │
           │               │
           │     44 KB     │
           │      RAM      │
           │               │
           │               │ 0xA9FF
           ├───────────────┤
    0xB000 │               │
           │     16 KB     │
           │      MMU      │
           │               │ 0xEFFF
           ├───────────────┤
    0xF000 │      4 KB     │
           │      ROM      │ 0xFFFF
           └───────────────┘
```
<!--- MARKUP.INSERT.TEXT.STOP: ID=MMU.Boot.Memory.Map -->



```
           ┌───────────────┐
  0x000000 │               │
           │               │
           │    920 KB     │
           │      RAM      │
           │               │
           │               │ 0x0FBFFF
           ├───────────────┤
  0x0FC000 │     16 KB     │
           │    MMU I/O    │ 0x0EFFFF
           ├───────────────┤
  0x0F0000 │               │
           │     32 KB     │
           │      ROM      │
           │               │ 0x0F7FFF
           ├───────────────┤
  0x0F8000 │               │
           │     32 KB     │
           │      ROM      │
           │               │ 0x0FFFFF
           └───────────────┘
```
