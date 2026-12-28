

# Linux OS: Architecture, Internals and How It Works

## 1. Introduction to Linux

Linux is an open-source, Unix-like operating system built around the Linux kernel.

It manages the interaction between computer hardware and software applications.

Linux is widely used in:
- Servers and cloud infrastructure.
- Android-based devices.
- Supercomputers.
- Embedded systems and IoT devices.
- Cybersecurity and networking.
- Development environments.
- Containers and virtualization platforms.

**Important distinction:**

Linux technically refers to the kernel. A complete Linux operating system usually combines the kernel with system libraries, utilities, services, package managers and applications. These combinations are commonly called Linux distributions.

Examples:
- Ubuntu
- Debian
- Fedora
- Arch Linux
- Linux Mint
- Red Hat Enterprise Linux

---

## 2. What Is an Operating System?

An operating system (OS) is system software that manages hardware resources and provides an environment for applications to execute.

Without an operating system, applications would need to communicate directly with hardware and independently manage resources.

### Major responsibilities

1. Process management.
2. Memory management.
3. File system management.
4. Device management.
5. Security and permissions.
6. Networking.
7. Resource allocation.
8. User interaction.

### Basic operating system architecture

```text
+----------------------------------+
|        User Applications         |
| Browser | Editor | Terminal      |
+----------------------------------+
|       System Libraries           |
| libc | Other Runtime Libraries   |
+----------------------------------+
|        System Call Interface     |
+----------------------------------+
|          Linux Kernel            |
| Process | Memory | Filesystem    |
| Network | Drivers | Security     |
+----------------------------------+
|            Hardware              |
| CPU | RAM | SSD | GPU | Devices  |
+----------------------------------+
```

The kernel acts as the central resource manager.

---

## 3. Linux Kernel Architecture

The Linux kernel is the core component responsible for controlling hardware and managing system resources.

Linux uses a **monolithic kernel architecture with modular support**.

This means many core operating system services run in kernel space, while loadable kernel modules allow functionality such as device drivers to be added or removed.

### Major kernel subsystems

| Subsystem | Responsibility |
|---|---|
| Process scheduler | Allocates CPU time |
| Memory manager | Manages RAM and virtual memory |
| VFS | Provides a common filesystem interface |
| Network stack | Handles network communication |
| Device drivers | Communicate with hardware |
| Security subsystem | Enforces access and security policies |
| IPC | Enables inter-process communication |

### Kernel space vs user space

Linux separates execution into two major privilege areas.

**Kernel space:**
- Privileged execution.
- Access to hardware and kernel memory.
- Handles system calls and interrupts.
- Executes core kernel services.

**User space:**
- Runs ordinary applications.
- Has restricted hardware and memory access.
- Uses system calls to request kernel services.

This separation improves security and system stability.

---

## 4. How Linux Boots Up

Booting is the process of starting the operating system after powering on a computer.

### Linux boot sequence

```text
Power On
   |
   v
BIOS / UEFI
   |
   v
Bootloader (GRUB)
   |
   v
Linux Kernel Loads
   |
   v
Initial RAM Filesystem (initramfs)
   |
   v
Root Filesystem Mounted
   |
   v
init / systemd
   |
   v
System Services Start
   |
   v
Login Screen / Terminal
```

### Explanation

**Step 1: BIOS / UEFI**

The firmware initializes essential hardware and identifies a bootable device.

**Step 2: Bootloader**

A bootloader such as GRUB loads the selected Linux kernel into memory and provides boot configuration.

**Step 3: Kernel initialization**

The kernel initializes CPU-related facilities, memory management, device drivers and other core subsystems.

**Step 4: initramfs**

The initial RAM filesystem provides temporary tools and drivers needed to locate and mount the actual root filesystem.

**Step 5: Root filesystem**

The kernel switches to the real root filesystem once it is available.

**Step 6: systemd**

On many modern distributions, systemd is the first userspace process, PID 1. It starts and manages system services.

**Step 7: Login**

The system becomes ready for users to log in through a graphical interface or terminal.

---

## 5. Process Management in Linux

A process is an instance of a running program.

For example:
- Opening Firefox creates processes.
- Running a Python script creates a process.
- Starting an SSH server involves a service process.

Linux assigns every process a unique Process ID (PID).

### Important process concepts

| Concept | Meaning |
|---|---|
| PID | Process identifier |
| PPID | Parent process identifier |
| Process state | Current execution state |
| Scheduler | Determines CPU execution time |
| Context switching | Switching CPU execution between tasks |
| Thread | An execution unit within a process |

### Common process states

- Running or runnable.
- Interruptible sleep.
- Uninterruptible sleep.
- Stopped.
- Zombie.

A zombie process has finished execution but still has an entry in the process table because its parent has not collected its exit status.

### Useful commands

```bash
# Display running processes
ps aux

# Interactive process monitoring
top

# Find a process
pgrep firefox

# Display process tree
pstree

# Terminate a process
kill PID

# Send a termination signal
kill -15 PID
```

### How Linux creates processes

Two important system calls are:

- `fork()`: Creates a child process based on the calling process.
- `execve()`: Replaces the current process image with a new program.

A typical shell workflow uses process creation and program execution to launch commands.

Example:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        printf("Child process running\n");
        execlp("ls", "ls", "-l", NULL);
    }
    else if (pid > 0) {
        wait(NULL);
        printf("Parent process completed\n");
    }

    return 0;
}
```

The child process attempts to execute `ls`, while the parent waits for it to finish.

---

## 6. Memory Management in Linux

Memory management controls how applications use RAM and how the operating system allocates memory.

Linux uses **virtual memory** to provide each process with its own virtual address space.

### Virtual memory

Applications work with virtual addresses rather than directly accessing physical RAM addresses.

The Memory Management Unit (MMU), together with kernel-managed page tables, translates virtual addresses into physical addresses.

### Important concepts

**Pages:** Fixed-size units of virtual memory management.

**Page tables:** Data structures used to map virtual addresses to physical memory.

**Demand paging:** Loads or allocates memory pages when they are needed.

**Swap:** Uses storage as backing space for memory pages, although it is much slower than RAM.

**Page cache:** Keeps file data in RAM to improve filesystem performance.

### Memory architecture

```text
Application
     |
     v
Virtual Address Space
     |
     v
Page Tables
     |
     v
Memory Management Unit
     |
     v
Physical RAM
     |
     v
Storage / Swap (when needed)
```

### Useful commands

```bash
# Display RAM usage
free -h

# Detailed memory information
cat /proc/meminfo

# Display swap information
swapon --show

# Monitor memory and processes
top
```

---

## 7. Linux File System

Linux organizes files and directories through a hierarchical filesystem structure.

Unlike systems that use drive letters as the primary filesystem namespace, Linux normally starts from a single root directory: `/`.

### Important directories

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/home` | User home directories |
| `/root` | Root user's home directory |
| `/etc` | System configuration |
| `/bin` | Essential user commands on systems where this path exists |
| `/usr` | User applications and shared resources |
| `/var` | Logs and variable application data |
| `/tmp` | Temporary files |
| `/dev` | Device interfaces |
| `/proc` | Process and kernel information |
| `/sys` | Kernel and device information |
| `/boot` | Boot-related files |
| `/mnt` | Temporary mount points |

### Everything is a file?

Linux follows a file-oriented design.

Many resources are represented through file-like interfaces, including:
- Regular files.
- Directories.
- Device nodes.
- Pipes.
- Sockets.

However, not every kernel resource is literally an ordinary file. The interfaces in `/proc` and `/sys`, for example, expose kernel information through virtual filesystems.

### Common file commands

```bash
# Show current directory
pwd

# List files
ls -lah

# Create a directory
mkdir projects

# Create a file
touch notes.txt

# Copy a file
cp notes.txt backup.txt

# Move or rename a file
mv notes.txt new_notes.txt

# Remove a file
rm new_notes.txt

# Display file contents
cat backup.txt
```

---

## 8. Linux Permissions and Security

Linux uses a permission system to control access to files and directories.

Three primary permission categories:

- User (owner).
- Group.
- Others.

Three basic permissions:

| Permission | Symbol | Meaning |
|---|---|---|
| Read | r | Read file contents |
| Write | w | Modify contents |
| Execute | x | Execute a file or traverse a directory |

Example:

```text
-rwxr-xr--
```

Breakdown:

- Owner: Read, write, execute.
- Group: Read, execute.
- Others: Read only.

### Permission commands

```bash
# Display file permissions
ls -l

# Change file permissions
chmod 755 script.sh

# Change file ownership
sudo chown user:group script.sh

# Run a command with elevated privileges
sudo command
```

### What does 755 mean?

Linux permissions can be represented numerically:

- Read = 4
- Write = 2
- Execute = 1

Therefore:

- 7 = 4 + 2 + 1
- 5 = 4 + 1
- 5 = 4 + 1

`chmod 755 script.sh` gives the owner full permissions and gives the group and others read and execute permissions.

**Security principle:** Use the least privilege necessary. Avoid running ordinary applications as root.

---

## 9. Device Drivers and Hardware Communication

A device driver is software that allows the operating system to communicate with a hardware device.

Examples:
- Graphics drivers.
- Storage drivers.
- Network interface drivers.
- USB drivers.
- Audio drivers.

### How hardware communication works

```text
Application
    |
    v
System Call / Kernel Interface
    |
    v
Kernel Subsystem
    |
    v
Device Driver
    |
    v
Hardware Device
```

### Interrupts

Hardware devices can generate interrupts to notify the CPU that an event needs attention.

Examples:
- Network packet received.
- Keyboard input.
- Storage operation completed.

The kernel handles the interrupt using appropriate interrupt-handling mechanisms.

### Direct Memory Access (DMA)

DMA allows compatible hardware devices to transfer data to or from memory with limited CPU involvement.

This improves efficiency for operations such as storage and network transfers.

### Useful commands

```bash
# Display PCI devices
lspci

# Display USB devices
lsusb

# Display kernel messages
dmesg

# Display loaded kernel modules
lsmod
```

---

## 10. Networking in Linux

Linux includes a networking stack that handles communication between applications and network interfaces.

### Networking layers

```text
Application Layer
       |
Transport Layer
 TCP / UDP
       |
Internet Layer
      IP
       |
Network Interface Layer
       |
Network Hardware
```

### How an application sends data

1. An application creates a socket.
2. It uses socket APIs to communicate.
3. The kernel networking stack processes the data.
4. TCP or UDP handles transport-level communication.
5. IP handles packet addressing and routing.
6. The network driver communicates with the network interface.
7. Data travels through the network.

### Useful Linux commands

```bash
# Display IP configuration
ip addr

# Display routing table
ip route

# Test connectivity
ping example.com

# Display listening ports and sockets
ss -tulnp

# Display DNS configuration
cat /etc/resolv.conf

# Test HTTP communication
curl -I https://example.com
```

---

## 11. System Calls: How Applications Talk to the Kernel

A system call is a controlled entry point through which a user-space application requests a service from the kernel.

Applications cannot directly perform privileged kernel operations.

### Common system calls

| System Call | Purpose |
|---|---|
| `open()` | Open a file |
| `read()` | Read data |
| `write()` | Write data |
| `close()` | Close a file descriptor |
| `fork()` | Create a child process |
| `execve()` | Execute another program |
| `wait()` | Wait for a child process |
| `socket()` | Create a socket |
| `mmap()` | Map memory |

### Example: Reading a file

```text
Application
     |
     v
read() system call
     |
     v
Kernel
     |
     v
Filesystem subsystem
     |
     v
Storage or Page Cache
     |
     v
Data returned to application
```

A system call may involve a transition from user mode to kernel mode. The kernel validates the request, performs the required operation and returns a result.

---

## 12. Linux Services and systemd

Modern Linux distributions commonly use systemd to initialize and manage system services.

A service is a background program that performs a particular function.

Examples:
- SSH server.
- Web server.
- Database service.
- Network management service.

### Common systemctl commands

```bash
# Check service status
systemctl status ssh

# Start a service
sudo systemctl start ssh

# Stop a service
sudo systemctl stop ssh

# Restart a service
sudo systemctl restart ssh

# Enable a service at startup
sudo systemctl enable ssh

# Disable startup
sudo systemctl disable ssh
```

Service names may vary between distributions. For example, an SSH server service may be called `ssh` or `sshd`.

### Difference between start and enable

- `start`: Runs the service now.
- `enable`: Configures the service to start automatically during boot.

---

## 13. Linux Shell and Command Interpreter

A shell is a program that accepts commands and allows users to interact with the operating system.

Popular shells include:
- Bash.
- Zsh.
- Fish.
- Dash.

### Shell workflow

```text
User enters command
       |
       v
Shell interprets command
       |
       v
Command or program executes
       |
       v
Output returned
       |
       v
Terminal displays result
```

### Important commands

```bash
# Current user
whoami

# Current date and time
date

# Display command history
history

# Environment variables
printenv

# Search for a command
which python

# Find files
find . -name "*.py"

# Search text inside files
grep "error" application.log
```

### Pipes and redirection

A pipe passes the output of one command as input to another.

```bash
ps aux | grep python
```

Redirection sends output into a file:

```bash
ls -lah > files.txt
```

Append output:

```bash
date >> files.txt
```

---

## 14. Linux Package Management

A package manager installs, updates and removes software while handling dependencies.

Different distributions use different package management systems.

| Distribution | Package Manager |
|---|---|
| Ubuntu / Debian | APT |
| Fedora | DNF |
| Arch Linux | Pacman |
| openSUSE | Zypper |

### Ubuntu / Debian examples

```bash
# Update package information
sudo apt update

# Upgrade installed packages
sudo apt upgrade

# Install Git
sudo apt install git

# Remove a package
sudo apt remove git

# Search for a package
apt search nginx
```

Package managers help maintain software consistency and dependency management.

---

## 15. How Linux Handles a Program from Start to Finish

Consider executing:

```bash
python3 app.py
```

What actually happens?

1. The shell receives the command.
2. It identifies the executable `python3`.
3. The shell creates a child process or otherwise arranges execution.
4. The `execve()` system call loads the Python interpreter.
5. The kernel creates the process's virtual memory mappings.
6. The dynamic linker loads required shared libraries.
7. The Python interpreter reads and executes `app.py`.
8. When the application requests files or network access, it uses operating-system interfaces and system calls.
9. The scheduler allocates CPU time to the process.
10. When execution ends, the process exits and the parent can collect its exit status.

This is an example of how the shell, kernel, memory manager, scheduler, filesystem and CPU cooperate.

---

## 16. Practical Linux Labs

Use a Linux virtual machine, an existing Linux installation or WSL (Windows Subsystem for Linux).

### Lab 1: Explore the filesystem

```bash
pwd
ls -lah /
cd /home
mkdir linux-lab
cd linux-lab
touch test.txt
```

**Objective:** Understand directory navigation and file creation.

### Lab 2: Understand running processes

```bash
ps aux
top
sleep 300 &
jobs
pgrep sleep
```

**Objective:** Identify processes and understand background execution.

### Lab 3: Understand permissions

```bash
touch sample.sh
ls -l sample.sh
chmod 755 sample.sh
ls -l sample.sh
```

**Objective:** Observe how file permissions change.

### Lab 4: Explore memory

```bash
free -h
cat /proc/meminfo
```

**Objective:** Understand available memory, used memory and memory statistics.

### Lab 5: Explore networking

```bash
ip addr
ip route
ss -tuln
ping -c 4 example.com
```

**Objective:** Inspect network interfaces, routing and connectivity.

### Lab 6: Inspect system information

```bash
uname -a
hostnamectl
uptime
lscpu
lsblk
```

**Objective:** Understand the hardware and kernel information exposed by Linux.

---

## 17. Linux in Modern Software Engineering

Linux is important because many modern software systems run on Linux-based infrastructure.

### Cloud computing

Linux powers a large portion of cloud server infrastructure.

### DevOps

Linux is commonly used for:
- CI/CD pipelines.
- Server administration.
- Deployment automation.
- Shell scripting.
- Infrastructure monitoring.

### Containers

Docker containers commonly use Linux kernel features such as:

- Namespaces: Isolate views of system resources.
- Cgroups: Control and account for resource usage.
- Linux capabilities: Divide privileged operations into smaller permissions.

Containers share the host kernel rather than each running a separate full operating system kernel.

### Artificial Intelligence and Machine Learning

Linux is widely used for:
- Python development.
- GPU computing.
- ML model training.
- Data engineering.
- AI deployment.
- Distributed computing.

### Cybersecurity

Linux provides tools and interfaces for:
- Network monitoring.
- Log analysis.
- Security testing.
- Access control.
- System auditing.

---

## 18. Linux Learning Roadmap

| Stage | Topics |
|---|---|
| Beginner | Terminal, commands, files and directories |
| Intermediate | Permissions, users, processes and services |
| Advanced | Kernel, memory, system calls and networking |
| Engineering | Shell scripting, automation and system administration |
| Specialized | Containers, DevOps, security and kernel development |

### Suggested projects

1. Build a Linux system information script.
2. Create a process-monitoring tool using Python.
3. Develop a log analyzer.
4. Build a basic backup automation script.
5. Create a service monitoring tool.
6. Configure and deploy a web server.
7. Explore Linux process creation using C.
8. Build a simple shell interpreter.

---

## 19. Knowledge Check

Answer these without immediately searching for solutions.

### 2-mark questions

1. What is the Linux kernel?
2. What is the difference between user space and kernel space?
3. What is a process ID?
4. What is a system call?
5. What is the purpose of a device driver?

### 4-mark questions

1. Explain the Linux boot process.
2. Explain virtual memory and the role of page tables.
3. Describe Linux file permissions with an example.
4. Explain how Linux executes a program.
5. Differentiate between `fork()` and `execve()`.

### 5-mark application questions

1. A Linux server is running slowly. Explain how you would investigate CPU, memory and process usage.

2. A Python application cannot access a file even though the file exists. Explain how you would investigate Linux permissions and ownership.

3. A web application is running, but users cannot connect to it. Describe how you would investigate the process, listening port, network interface and firewall.

4. Explain how a Linux operating system coordinates the CPU, RAM, storage and network interface while running a web server.

5. Explain why Linux containers are useful in modern software deployment.

---

## 20. Final Understanding

Linux is much more than a command-line operating system.

It is a system that coordinates hardware, processes, memory, files, devices and networks through the kernel.

Understanding Linux internals gives software developers a deeper understanding of:

- How programs execute.
- How memory is managed.
- How applications communicate with hardware.
- How servers operate.
- How containers work.
- How cloud infrastructure is managed.

**The real objective is not memorizing Linux commands. It is understanding what the operating system does when you execute those commands.**

### References and Further Learning

- Linux Kernel Documentation: https://docs.kernel.org/
- Linux man-pages: https://man7.org/linux/man-pages/
- The Linux Command Line: https://linuxcommand.org/
- Ubuntu Documentation: https://documentation.ubuntu.com/
- Linux Journey: https://linuxjourney.com/
- Operating Systems: Three Easy Pieces: https://pages.cs.wisc.edu/~remzi/OSTEP/

