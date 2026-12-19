

# Single Board Computer for 6502 Microprocessors (SBC6502)

## <sub>[Overview](README_Overview.md) &nbsp;&nbsp;</sub> [SBC6502 Hardware](README_SBC6502.md) &nbsp;&nbsp; <sub>[Virtual Memory Kernel (VMK)](README_VMK.md)</sub>

## <sub>[Bus/Backplane](README_SBC6502_Backplane.md)</sub> &nbsp;&nbsp; <sub>[Processor](README_SBC6502_Processor.md)</sub> &nbsp;&nbsp; [Memory Management Unit (MMU)](README_SBC6502_MemoryManagementUnit.md) &nbsp;&nbsp; <sub>[Memory Map](README_SBC6502_MemoryMap.md)</sub>

## <sub>[Hardwired Configuration](README_SBC6502_MMU_Hardwired.md)</sub> &nbsp;&nbsp; [Dynamic Configuration](README_SBC6502_MMU_Dynamic.md)

<!--- MARKUP.INSERT.TEXT.START: ID=SBC6502.Header -->
***A lifelong learning experience ...***

---
<!--- MARKUP.INSERT.TEXT.STOP: ID=SBC6502.Header -->

<!--- MARKUP.INSERT.TEXT.START: ID=MMU.Reqs -->
Requirements for the Memory Management Unit (MMU) are:

*   Kernel and User modes: must provide a protected sandbox for users processes.
*   Boot Mode: provides an unprotected standard 64KB memory footprint during booting.
*   In the spirit of retro-computing, control logic will be implemented with Small Scale Integration (SSI) 7400 series ICs.  (We will not be using the 74610, 611, 612 or 631 ICs.)  However, LSI devices, FPLAs, and Arduinos may be used for complex functions such as video, mass storage and serial communication; objectives not within the scope of this project.
<!--- MARKUP.INSERT.TEXT.STOP: ID=MMU.Reqs -->

*   A configurable MMU allowing variable address bus widths and page sizes.
*   Up to a 24-bit 16MB address space shared by RAM, ROM and memory mapped I/O.
*   Page sizes varying from 128 thru 32768 bytes.


The MMU’s Configuration Registers (CR0 & CR1) are programmable at boot time and determine how the MMU maps virtual addresses.  The 2 memory-mapped configuration registers control:

* The number of effective memory bits; the total address space of the CPU
* The number of bits in a Process ID (PID)
* The size of each memory page
* The number of process bits used to address a page segment


```
CR0 - Config Register 0

    ┌───────┬───────┐
    │7 6 5 4 3 2 1 0│
    └───┬───┴───┬───┘
        │       └─────┤ # Page Offset Bits (0-15 bits)
        │
        └─────────────┤ # Page Segment Bits (0-15 bits)


CR1 - Config Register 1

    ┌───────────────┐
    │7 6 5 4 3 2 1 0│
    └──┬──┴────┬────┘
       │       └──────┤ # Effective Address Bits (0-31 bits)
       │
       └──────────────┤ # PID Bits (0-6 bits)


MSV(s) - Memory Segment Vector(s)

                    ┌───────────────┐
                    │7 6 5 4 3 2 1 0│─┤ MSV low
                    └───────────────┘
                    .               .
    ┌───────────────┐               .
    │7 6 5 4 3 2 1 0│─────────────────┤ MSV high
    └───────────────┘               .
    .               .               .
    ┌─┬─┬─┬─────────────────────────┐
    │5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0│
    └┬┴┬┴┬┴────────────┬────────────┘
     │ │ │             └──────────────┤ Upper Effective Address Bits (0-13 bits)
     │ │ │
     │ │ └────────────────────────────┤ Page Dirty
     │ │
     │ └──────────────────────────────┤ Write Enable
     │
     └────────────────────────────────┤ Vector Enable



R0 - Mode Register

    ┌─┬─┬───────────┐
    │7 6 5 4 3 2 1 0│
    └┬┴┬┴─────┬─────┘
     │ │      └───────┤ PID (1-6 bits)
     │ │
     │ └──────────────┤ ~Kernel Mode (0 is enabled) / User Mode (1 is enabled)
     │
     └────────────────┤ ~Boot Mode (0 is enabled) / Address Translate Mode (1 is enanled)


R1 - Status Register

    ┌─┬─┬─┬─┬─┬─┬─┬─┐
    │7 6 5 4 3 2 1 0│
    └┬┴┬┴┬┴┬┴┬┴┬┴┬┴┬┘
     │ │ │ │ │ │ │ └──┤ Boot Address Error

```
