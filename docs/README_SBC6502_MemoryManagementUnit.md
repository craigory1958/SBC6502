

# Single Board Computer for 6502 Microprocessors (SBC6502)

## <sub>[Overview](README_Overview.md) &nbsp;&nbsp;</sub> [SBC6502 Hardware](README_SBC6502.md) &nbsp;&nbsp; <sub>[Virtual Memory Kernel (VMK)](README_VMK.md)</sub>

## <sub>[Bus/Backplane](README_SBC6502_Backplane.md)</sub> &nbsp;&nbsp; <sub>[Processor](README_SBC6502_Processor.md)</sub> &nbsp;&nbsp; [Memory Management Unit (MMU)](README_SBC6502_MemoryManagementUnit.md) &nbsp;&nbsp; <sub>[Memory Map](README_SBC6502_MemoryMap.md)</sub>

## <sub>[Hardwired Configuration](README_SBC6502_MMU_Hardwired.md)</sub> &nbsp;&nbsp; <sub>[Dynamic Configuration](README_SBC6502_MMU_Dynamic.md)</sub>

<!--- MARKUP.INSERT.TEXT.START: ID=SBC6502.Header -->
***A lifelong learning experience ...***

---
<!--- MARKUP.INSERT.TEXT.STOP: ID=SBC6502.Header -->

<!--- MARKUP.MARK.TEXT.START: ID=MMU.Reqs -->

Requirements of a Memory Management Unit (MMU) are:

*   Kernel/User Mode - Provide a protected sandbox for users processes.
*   Boot Mode - Provides an unprotected standard 64KB memory footprint during booting.
*   In the spirit of retro-computing, control logic will be implemented with Small Scale Integration (SSI) 7400 series ICs.  (We will not be using the 74610, 611, 612 or 631 ICs.)  However, LSI devices, FPLAs, and Arduinos may be used for complex functions such as video, mass storage and serial communication; objectives not within the scope of this project.

<!--- MARKUP.MARK.TEXT.STOP: ID=MMU.Reqs -->

Intercept CPU's physical address
Use current process id and upper address bits to index segment table
Concatinate address vector and lower address bits to generate an effective address

The MMU provides a protected Kernal Mode by intercepting the BRK and RTI instructions and preventing out of bound address references.

<!--- MARKUP.MARK.TEXT.START: ID=MMU.Boot.Memory.Map -->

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
<!--- MARKUP.MARK.TEXT.STOP: ID=MMU.Boot.Memory.Map -->
