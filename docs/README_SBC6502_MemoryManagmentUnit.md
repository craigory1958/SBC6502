

# Single Board Computer for 6502 Microprocessors (SBC6502)

## <sub>[Overview](README_Overview.md) &nbsp;&nbsp;</sub> [SBC6502 Hardware](README_SBC6502.md) &nbsp;&nbsp; <sub>[Virtual Memory Kernel (VMK)](README_VMK.md)</sub>

## <sub>[Bus/Backplane](README_SBC6502_Backplane.md)</sub> &nbsp;&nbsp; <sub>[Processor](README_SBC6502_Processor.md)</sub> &nbsp;&nbsp; [Memory Managment Unit (MMU)](README_SBC6502_MemoryManagmentUnit.md) &nbsp;&nbsp; <sub>[Memory Map](README_SBC6502_MemoryMap.md)</sub>

## <sub>[Hardwired Configuration](README_SBC6502_MMU_Hardwired.md)</sub> &nbsp;&nbsp; <sub>[Dynamic Configuration](README_SBC6502_MMU_Dynamic.md)</sub>

<!--- MARKUP.INSERT.TEXT.START: ID=SBC6502.Header -->
***A lifelong learning experience ...***

---
<!--- MARKUP.INSERT.TEXT.STOP: ID=SBC6502.Header -->

<!--- MARKUP.MARK.TEXT.START: ID=MMU.Reqs -->

Requirements for the Memory Management Unit (MMU) are:

*   Support of Kernel and User modes.
*   Support of a boot mode.
*   All control logic implemented with Small Scale Integration (SSI) 7400 series ICs.  (We will not be using the 74610, 611, 612 or 631 ICs.)  However, LSI devices (and Arduinos) may be used for complex functions such as video, mass storage and serial communication; objectives not within the scope of this project.

<!--- MARKUP.MARK.TEXT.STOP: ID=MMU.Reqs -->

> Initial implementation will be a fixed 20-bit 1MB address space, fixed 1024 byte page size, and a fixed 8K segment lookup table.


The MMU provides a protected Kernal Mode by intercepting the BRK and RTI instructions and preventing out of bound address references.
