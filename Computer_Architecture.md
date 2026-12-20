Computer Architecture: Understanding How Computers Work

1. Introduction to Computer Architecture

Computer architecture describes the design, organization, and operation of a computer system.

It explains how different hardware components work together to execute instructions, process information, and store data.

A computer is not simply a collection of electronic components. It is an interconnected system where every component has a specific responsibility.

The major components include:

- Central Processing Unit (CPU)
- Random Access Memory (RAM)
- Storage devices
- Input and output devices
- Motherboard
- System buses
- Cache memory

Understanding computer architecture helps explain what happens when a program runs and how software interacts with physical hardware.

---

2. Basic Structure of a Computer

A traditional computer system can be understood through five major functional units.

2.1 Input Unit

The input unit receives information and instructions from external devices.

Examples:

- Keyboard
- Mouse
- Microphone
- Scanner
- Touchscreen

The input unit allows users and external systems to provide information to the computer.

2.2 Central Processing Unit

The CPU executes program instructions and performs calculations and logical operations.

It contains several important components:

- Arithmetic Logic Unit (ALU)
- Control Unit (CU)
- Registers

2.3 Memory Unit

The memory unit stores instructions and data required during program execution.

Examples include:

- CPU registers
- Cache memory
- RAM

2.4 Storage Unit

Storage devices retain information even when the computer is powered off.

Examples:

- SSD
- HDD
- USB flash drive

2.5 Output Unit

The output unit communicates processed information to users or other systems.

Examples:

- Monitor
- Speakers
- Printer

Basic Computer Architecture

        INPUT DEVICES
              |
              v
       +-------------+
       |     CPU     |
       |             |
       |    ALU      |
       | Control Unit|
       |  Registers  |
       +-------------+
              |
              v
       +-------------+
       |   MEMORY    |
       |             |
       | Cache / RAM |
       +-------------+
              |
              v
       +-------------+
       |   STORAGE   |
       |   SSD / HDD |
       +-------------+
              |
              v
        OUTPUT DEVICES

This is a simplified functional representation. Actual computer systems use more complex interconnections and memory hierarchies.

---

3. Understanding the CPU

The Central Processing Unit is responsible for executing instructions.

It is often called the brain of a computer, although this analogy is only a simplified way of describing its role.

The CPU performs operations such as:

- Mathematical calculations
- Logical comparisons
- Data movement
- Instruction execution
- Control-flow operations

3.1 Arithmetic Logic Unit (ALU)

The ALU performs arithmetic and logical operations.

Arithmetic operations include:

- Addition
- Subtraction
- Multiplication
- Division

Logical operations include:

- AND
- OR
- NOT
- XOR
- Comparisons

Example:

A = 10
B = 5

A + B = 15
A - B = 5
A > B = TRUE

The ALU performs the required operations as part of instruction execution.

3.2 Control Unit (CU)

The Control Unit coordinates the activities of the CPU.

Its responsibilities include:

- Fetching instructions
- Decoding instructions
- Controlling data movement
- Coordinating execution

It determines which operations need to be performed and coordinates the relevant hardware components.

3.3 Registers

Registers are small, extremely fast storage locations inside the CPU.

They temporarily hold information needed during instruction execution.

Some important registers include:

Register| Purpose
Program Counter (PC)| Holds the address of the next instruction
Instruction Register (IR)| Holds the current instruction
Accumulator| Stores intermediate results in architectures that use it
Stack Pointer (SP)| Tracks the top of the stack
General Purpose Registers| Store temporary data and operands

Registers are much faster to access than ordinary RAM.

---

4. The Fetch-Decode-Execute Cycle

The CPU executes instructions through a repeated process commonly known as the instruction cycle.

Stage 1: Fetch

The CPU retrieves the next instruction from memory.

The Program Counter contains the address of the instruction to be fetched.

Stage 2: Decode

The Control Unit interprets the instruction.

It determines:

- What operation is required.
- Which operands are needed.
- Where the operands are located.

Stage 3: Execute

The CPU performs the requested operation.

This may involve the ALU, registers, memory, or other execution units.

Stage 4: Store or Write Back

The result is written to the appropriate destination, such as a register or memory location.

Example

Consider:

A = 10
B = 20
C = A + B

A simplified instruction sequence could be:

LOAD A
LOAD B
ADD A, B
STORE C

The CPU fetches and executes the instructions, and the final result becomes:

C = 30

The exact instruction sequence depends on the processor architecture and compiler.

---

5. Understanding Binary Representation

Computers represent and process information using binary digits.

A binary digit is called a bit.

A bit can have one of two values:

0 or 1

Electronic circuits use physical states, such as voltage levels, to represent these logical values.

5.1 Bits and Bytes

Unit| Size
Bit| One binary digit
Nibble| 4 bits
Byte| 8 bits
Kilobyte (KB)| 1,000 bytes
Megabyte (MB)| 1,000 KB
Gigabyte (GB)| 1,000 MB
Terabyte (TB)| 1,000 GB

These decimal units are commonly used by storage manufacturers. Memory and operating-system tools may also use binary units such as KiB, MiB, and GiB.

5.2 Binary to Decimal Conversion

Consider the binary number:

1011

Each position represents a power of two.

1 × 2³ = 8
0 × 2² = 0
1 × 2¹ = 2
1 × 2⁰ = 1

Therefore:

8 + 0 + 2 + 1 = 11

So:

Binary 1011 = Decimal 11

5.3 Decimal to Binary Conversion

Consider decimal number 13.

Repeatedly divide by 2 and record the remainders.

13 / 2 = 6 remainder 1
 6 / 2 = 3 remainder 0
 3 / 2 = 1 remainder 1
 1 / 2 = 0 remainder 1

Read the remainders from bottom to top:

1101

Therefore:

Decimal 13 = Binary 1101

---

6. Understanding Memory Hierarchy

A computer uses multiple types of memory because no single memory technology provides the ideal combination of speed, capacity, cost, and persistence.

This arrangement is called the memory hierarchy.

Main Memory Levels

1. CPU Registers
2. CPU Cache
3. RAM
4. Secondary Storage

Memory Hierarchy Diagram

          FASTEST
             |
          REGISTERS
             |
           CACHE
          L1 / L2 / L3
             |
            RAM
             |
         SSD / HDD
             |
          SLOWEST

Generally:

- Higher levels provide faster access.
- Higher levels have smaller capacities.
- Lower levels provide larger storage capacities.
- Lower levels are generally slower.

6.1 Cache Memory

Cache memory stores frequently or recently accessed information to reduce the time required to retrieve data.

Modern CPUs commonly contain multiple cache levels.

L1 Cache

- Very small.
- Extremely fast.
- Usually dedicated to individual CPU cores.

L2 Cache

- Larger than L1.
- Usually slower than L1.
- Often dedicated to a core, depending on processor design.

L3 Cache

- Generally larger than L1 and L2.
- Often shared between multiple CPU cores.

6.2 RAM

Random Access Memory temporarily stores data and instructions that active programs need.

Example:

When you open a browser:

1. The operating system loads the necessary program components into memory.
2. The CPU executes instructions using data from the memory hierarchy.
3. The browser uses RAM to maintain active tabs, page content, and other working information.

RAM is generally volatile, meaning its contents are not retained after power is removed.

6.3 Secondary Storage

Secondary storage retains data without continuous electrical power.

Examples include SSDs and HDDs.

Unlike RAM, secondary storage is designed for persistent data storage.

---

7. Understanding CPU Cores and Threads

Modern processors contain multiple execution cores.

A CPU core is a processing unit capable of executing instructions independently.

7.1 Single-Core Processor

A single-core CPU has one physical processing core.

It can execute instructions and switch between tasks, but it does not provide the same physical parallel execution capability as a multicore processor.

7.2 Multi-Core Processor

A multicore CPU contains multiple physical cores.

For example:

CPU
 |
 +-- Core 1
 |
 +-- Core 2
 |
 +-- Core 3
 |
 +-- Core 4

Multiple cores can execute different instruction streams concurrently.

7.3 Threads

A thread is a sequence of execution within a process.

Operating systems schedule threads for execution on available CPU resources.

Some processors support simultaneous multithreading (SMT), allowing a physical core to maintain and execute multiple hardware threads.

Important distinction:

- A physical core is a hardware execution resource.
- A hardware thread is a logical execution context exposed by the processor.
- A software thread is an execution unit managed by the operating system and programming environment.

Four CPU cores do not automatically mean that every application becomes four times faster.

Performance depends on workload, parallelism, memory access, synchronization, and other bottlenecks.

---

8. Understanding the System Bus

A system bus is a communication pathway that connects computer components.

Traditional computer architecture describes three major bus categories.

8.1 Data Bus

Transfers data between components.

8.2 Address Bus

Carries addresses identifying memory locations or other destinations.

8.3 Control Bus

Carries control and coordination signals.

Simplified Representation

        +---------+
        |   CPU   |
        +---------+
             |
      SYSTEM INTERFACE
             |
   +---------+---------+
   |         |         |
 Data     Address    Control
  Bus       Bus       Bus
   |         |         |
   +---------+---------+
             |
       +-----------+
       |  MEMORY   |
       +-----------+

Modern computers use complex interconnect technologies rather than relying on one simple shared bus for every component.

---

9. How Software Interacts with Hardware

Software cannot directly perform physical operations on hardware merely because a programmer writes a command.

The operating system and hardware architecture provide mechanisms through which software can request resources and operations.

Consider a Python program that reads a file.

with open("data.txt", "r") as file:
    content = file.read()

print(content)

A simplified explanation:

1. Python executes the file-reading operation.
2. The runtime requests file access through operating-system services.
3. The operating system checks permissions and file information.
4. The file system and storage driver coordinate access to the data.
5. The data is made available to the application.
6. Python receives the content and processes it.

This illustrates the relationship between application software, operating systems, device drivers, and hardware.

---

10. Understanding 32-Bit and 64-Bit Architecture

32-bit and 64-bit refer to processor architecture characteristics, including the width of certain registers and the supported address space.

32-Bit Architecture

A simplified 32-bit address model can represent:

2³² = 4,294,967,296 addresses

With byte-addressable memory, this corresponds to a theoretical address space of 4 GiB.

Actual usable memory depends on hardware, operating-system design, and reserved address regions.

64-Bit Architecture

A 64-bit architecture supports a much larger theoretical address space.

Modern 64-bit processors and operating systems may implement fewer address bits than the full theoretical 64-bit range.

Advantages include:

- Support for much larger address spaces.
- Access to more physical memory, subject to platform limits.
- Wider general-purpose registers in common 64-bit architectures.
- Support for modern software and operating-system environments.

A 64-bit processor can generally run compatible 32-bit software, depending on the operating system and compatibility support.

---

11. Understanding Hardware Performance

Computer performance depends on multiple components working together.

Important factors include:

CPU Clock Speed

Measured in Hertz, commonly GHz.

It describes clock cycles per second, not the number of completed instructions per second.

Instructions Per Cycle (IPC)

Represents how many instructions a processor completes per clock cycle on average under a particular workload.

Cache Size and Behaviour

Efficient cache usage can reduce delays caused by accessing slower memory.

RAM Capacity and Speed

Insufficient memory can force an operating system to use slower storage-backed memory mechanisms.

Storage Performance

SSD performance can significantly affect application loading, file operations, and system responsiveness.

Thermal Management

High temperatures may cause a processor to reduce its operating frequency to remain within safe thermal limits.

Power Limits

Processors operate under electrical and thermal constraints that influence sustained performance.

A processor with a higher advertised clock speed is not automatically faster in every workload.

---

12. Practical Experiments

Experiment 1: Convert Numbers Between Binary and Decimal

Write a Python program that converts decimal numbers into binary.

number = int(input("Enter a decimal number: "))

binary = bin(number)

print("Binary:", binary[2:])

Try:

- 5
- 10
- 13
- 25
- 100

Then create the reverse conversion using "int(binary_string, 2)".

Experiment 2: Inspect Your Computer's CPU

On Windows PowerShell:

Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed

This displays processor information reported by Windows.

Experiment 3: Inspect Available RAM

Get-CimInstance Win32_OperatingSystem |
Select-Object TotalVisibleMemorySize, FreePhysicalMemory

The values are reported in kilobytes.

Experiment 4: Observe Running Processes

Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 10 Name, Id, CPU

This displays processes with the highest accumulated CPU time.

Experiment 5: Compare Storage Devices

Get-PhysicalDisk |
Select-Object FriendlyName, MediaType, Size, HealthStatus

The output depends on what storage information Windows exposes.

---

13. Knowledge Check

Try answering these without looking at the explanations above.

1. What is computer architecture?
2. What are the major components of a CPU?
3. What is the difference between an ALU and a Control Unit?
4. Why are registers faster than RAM?
5. What happens during the fetch-decode-execute cycle?
6. Why do computers use binary representation?
7. What is the purpose of CPU cache?
8. What is the difference between a CPU core and a thread?
9. What are the responsibilities of data, address, and control buses?
10. Why does a 64-bit architecture support a larger address space than a 32-bit architecture?

---

14. Further Learning

Explore these subjects after understanding the fundamentals:

- Digital Logic Design
- Instruction Set Architecture (ISA)
- RISC and CISC architectures
- Pipelining
- Branch Prediction
- Cache Coherence
- Virtual Memory
- Memory Management Unit (MMU)
- Interrupts and Exceptions
- DMA (Direct Memory Access)
- GPU Architecture
- Parallel Computing

These subjects provide a deeper understanding of how modern computer systems are designed and optimized.

---

Conclusion

Computer architecture explains how hardware components cooperate to execute instructions and process information.

Understanding CPU operations, memory hierarchy, binary representation, instruction execution, and hardware-software interaction provides a foundation for learning operating systems, compiler design, embedded systems, networking, and software optimization.

A computer is not simply a machine that understands programming languages. It is a carefully engineered electronic system that executes machine instructions through physical hardware mechanisms.

To understand software deeply, understand the machine that executes it.