

# Single Board Computer for 6502 Microprocessors (SBC6502)

## [Overview](README_Overview.md) &nbsp;&nbsp; <sub>[SBC6502 Hardware](README_SBC6502.md)</sub> &nbsp;&nbsp; <sub>[Virtual Memory Kernel (VMK)](README_VMK.md)</sub>

<!--- MARKUP.INSERT.TEXT.START: ID=SBC6502.Header -->
***A lifelong learning experience ...***

---
<!--- MARKUP.INSERT.TEXT.STOP: ID=SBC6502.Header -->

<!--- MARKUP.MARK.TEXT.START: ID=SBC6502.Teaser -->

The *Single Board Computer for 6502 Microprocessors*\* is my amateur project to explore and understand the computer-science around multi-tasking operating systems and virtual** memory hardware.  The 6502 processor was chosen for its software and hardware simplicity (and challenges.)  And as a nod to the KIM-1 I used in an undergraduate project assignment.  All design decisions lean towards simplicity and implementing the minimum needed to study the stated topics using only small to medium scale integration ICs (7400 series logic).

> \* Click bait - after thinking about the goals of this project, I scraped the idea (at this time) of a single board computer.  I will want to swap out the virtual memory hardware to try out different solutions, for example.  And the projected chip count of the memory management logic necessitates the use of a  backplane design with modular logic cards.  A backplane allows the replacement of isolated logic sections until a final design is hammered out.  Although single board computer is a misnomer,  “SBC6502” will continue to be used as the project name (and GitHub repo name.)

<!--- MARKUP.MARK.TEXT.STOP: ID=SBC6502.Teaser -->

Ultimately this is both a hardware and software project.  Hardware is needed to map the 6502’s physical 16-bit address into a 24-bit (for example) effective\** memory space.  And software is required to manage and monitor virtual memory as processes are executed by the 6502 microprocessor.

The Memory Management Unit (MMU) provides architectural enhancements to the 6502 that the Virtual Memory Kernel (VMK) relies on to meet its required goals.   VMK requirements are listed here to remind me of the what the MMU must in the end support.  [VMK6502](https://github.com/craigory1958/VMK6502.git) is a separate GitHub project supporting the development of a Virtual Memory Kernel.


<!--- MARKUP.INSERT.TEXT.START: ID=VMK.Reqs -->
Requirements of a Virtual Memory Kernel (VMK) are:

*   Multi-Tasking – More than one active process in memory at a time.
*   Preemptive Tasking – Processes are blocked to allow other processes access to computer resources.
*   Kernel/User Mode – Certain system resources are protected from processes running in user mode.
*   Virtual Memory – Each process sees a continuous 64KB memory environment.
<!--- MARKUP.INSERT.TEXT.STOP: ID=VMK.Reqs -->

<!--- MARKUP.INSERT.TEXT.START: ID=MMU.Reqs -->
Requirements of a Memory Management Unit (MMU) are:

*   Kernel/User Mode - Provide a protected sandbox for users processes.
*   Boot Mode - Provides an unprotected standard 64KB memory footprint during booting.
*   In the spirit of retro-computing, control logic will be implemented with Small Scale Integration (SSI) 7400 series ICs.  (We will not be using the 74610, 611, 612 or 631 ICs.)  However, LSI devices, FPLAs, and Arduinos may be used for complex functions such as video, mass storage and serial communication; objectives not within the scope of this project.
<!--- MARKUP.INSERT.TEXT.STOP: ID=MMU.Reqs -->


> \** Virtual/Effective Memory - Traditionally, virtual memory architectures describe processors with large virtual memory spaces (a large number of address bits) mapped into smaller physical memory spaces (a small number of address bits.)  This was caused by the prohibitively expensive cost of physical memory.
>
> With the 6502, there is only the 16-bit, 64KB memory space.  And we want to provide each process its own (up to) 64KB memory space by allocating a larger physical memory space.  The MMU maps the 6502’s 16-bit physical address into a larger effective address.


## Mapping Memory

The Virtual Memory Kernel (VMK) and Memory Management Unit (MMU) work in concert to provide each running process a "standard" 64KB address space. This includes a Zero Page, a Stack, etc.

Parameters for the following discussion:

* 16-bit processor address - 64KB memory
* 20-bit effective address - 1MB total physical memory
* 6-bit page segment ID - 64 segemnts per process [6 = 20 effective address bits - 16 processor address bits]
* 10-bit page segment size - 1KB segment size [10 = 16 processor address bits - 6 page segment ID bits]
* 10-bit segment address size - 1024 segments [10 = 20 effective address bits - 10 page segment size bits]
* 7-bit process ID - 128 processes (1 kernel and 127 users processes)
* 13-bit segment vector index - 8KB MSV Table size [13 = 7 process ID bits + 6 page segment ID bits]

Physical memory is divided into 1KB fixed-sized page segments.  Each running process is assigned a unique PID.  The VMK assigns page segments to processes and corrdinates with the MMU by storing thes segment assignments in the Memory Segment Vector (MSV) Table.  The MSV Table is an allocation of memory-mapped I/O in page segments assigned to the Kernel, PID 0.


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
#### Each MSV is 16-bits wide (2 consecutive memory bytes): 3 segment status bits, 10 Segment Address Bits, and 3 unused bits.


```
             PID
     ┌─┬─────────────┐
     │?│0 0 0 1 0 0 1│ Mode Register
     └─┴──────┬──────┘
              │
              │        Segment ID    Segment Offset
              │      ┌───────────┬───────────────────┐
              │      │0 0 0 0 0 0│0 0 0 0 0 1 1 1 1 1│ Processor Address
              │      └─────┬─────┴─────────┬─────────┘
              │            │               │
              │            │               │
              │            │               └─────┐
              ∇            ∇                     │
       ┌─────────────┬───────────┐               │
   ┌───│0 0 0 1 0 0 1│0 0 0 0 0 0│ MSV index     │
   │   └─────────────┴───────────┘               │
   │                                             │
   │                                             │
   │                  Segment Address            │
   │   ┌─┬─┬─┬─────┬───────────────────┐         │
   └──>│?│?│?│x x x│0 1 0 0 1 1 1 1 0 0│ MSV     │
       └─┴─┴─┴─────┴─────────┬─────────┘         │
                             │                   │
                             │                   │
                             ∇                   ∇
                   ┌───────────────────┬───────────────────┐
                   │0 1 0 0 1 1 1 1 0 0│0 0 0 0 0 1 1 1 1 1│ Effective Address
                   └───────────────────┴───────────────────┘
```
#### Translating process 8's memory request of 0x01FF to a physical address of 0x6F01F.

This example supports 128 processes (7-bit PID) and would require 8MB to allocate an entire 64KB to each process.  A 20-bit effective address can address a total of only 1MB.  The VMK OS is may be required to swap in/out memory pages when to total amount of physical memory is samller than the possible total memory requeted by running processes. Implemeting an MMU that is configurable at boot time, allows simulation of memory usage under varying simulated process loads.
