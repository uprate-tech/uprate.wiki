# Operating System
An [operating system](https://en.wikipedia.org/wiki/Operating_system) (OS) is [system software](https://en.wikipedia.org/wiki/System_software) that manages computer hardware, software resources, and provides common services for [computer programs](https://en.wikipedia.org/wiki/Computer_program). It is responsible for handling the communication between hardware and software, as well as scheduling and managing the execution of [application software](https://en.wikipedia.org/wiki/Application_software) and [utility software](https://en.wikipedia.org/wiki/Utility_software).

## Fundamentals

### Basic Input/Output System (BIOS)
The BIOS is an interface that may be used to configure a bunch of hardware parameters of the machine itself.
Including the sequence of disks/drives that the machine will scan for an operating system boot sector loader immediately after its power up sequence (Power-On Self Test).
[BIOS Explained](https://www.youtube.com/watch?v=vsNW4sDj6j0&ab_channel=DellSupport)
[[Wiki](https://en.wikipedia.org/wiki/BIOS)]

### Unified Extensible Firmware Interface (UEFI)
The Unified Extensible Firmware Interface (UEFI) is a modern firmware interface replacing the traditional BIOS. It provides a standardized way for computers to boot up and interact with hardware during the pre-boot phase. UEFI offers several advantages over BIOS, including support for larger storage devices, faster boot times, advanced security features like Secure Boot, and greater flexibility for system customization. It facilitates easier development of firmware-based applications and operating systems, enhancing overall system functionality and compatibility.
[What is Unified Extensible Firmware Interface (UEFI)?](https://www.youtube.com/watch?v=l4Mw3ryJAN8)
[[Wiki](https://en.wikipedia.org/wiki/UEFI)]

### Power-On Self Test (POST)
The moment electricity enters the motherboard, a.k.a power on, the very first thing that runs is the POST [firmware](https://en.wikipedia.org/wiki/Firmware), located inside of the BIOS chip.
It tests the minimal key hardware required to boot the system up: keyboard, mouse, monitor, graphics card, RAM and CPU.
If any error is found, it will trigger a unique beeping pattern to indicate the type of error.
If no errors are found, then the BIOS will start checking the configured disks/drives for a boot sector in order to start the operating system boot sequence.
[POST and Boot Process](https://www.youtube.com/watch?v=PSnGuvylWBI&ab_channel=ARTDETAILS)
[[Wiki](https://en.wikipedia.org/wiki/Power-on_self-test)]

### Boot Sector
Is the first 4096 bytes, or 512 bytes for legacy systems, on a hard/floppy/optical/flash/rom disk which contains the machine code that will be used to execute the operating system's boot sequence.
If the boot sector contains the [magic number](https://en.wikipedia.org/wiki/Magic_number_(programming)) 0xAA55 in the last two bytes of the sector then the BIOS will try to execute it.
The boot sector loader, which is normally the program that resides in the boot sector, will load and transfer execution to the Operating System's Kernel.
[Boot Sector Games](https://www.youtube.com/watch?v=1UzTf0Qo37A)
[[Wiki](https://en.wikipedia.org/wiki/Boot_sector)]

### Kernel
Is a program, in raw machine code, right at the heart of a computer's Operating System. The Kernel has complete control over everything in the system of a computer, it is the portion that's always resident in the memory. The Kernel is also one of the first programs that's loaded on startup. As for, it connects and controls the application software to the hardware of a computer. The Kernel is thus the central component of a computer system and is responsible for executing programs, another responsibility of the Kernel is deciding what running program should be allocated to the processors. [What is a kernel](https://www.youtube.com/watch?v=mycVSMyShk8&t=209s&ab_channel=AndroidAuthority) [[Wiki](https://en.wikipedia.org/wiki/Kernel_(operating_system))]

### Drivers
Drivers are software that allows a computer to communicate with the hardware or devices. Drivers provide a software interface to hardware devices, this enables the Operating System and other computer programs to access hardware functions. The main purpose of a driver is to act as a translator between hardware devices and the applications or Operating System that uses it. [What is a Software Driver](https://www.youtube.com/watch?v=t-aRlwLI-b0&ab_channel=Techquickie) [[Wiki](https://en.wikipedia.org/wiki/Device_driver)]