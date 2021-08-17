# Introduction

Welcome to the Uprate Technologies software engineer theory course. This course is for software engineers of any experience level that would like a deeper understanding of how science, hardware, software and business work in tandem to produce valuable software solutions.

_**Note**_:
_This course will simply give you the minimum amount of knowledge needed to connect the dots all the way from electronics to enterprise applications. But since there is more to learn in programming than one could fit into one lifetime, we would still recommend expanding your personal knowledge on each of these topics once you have mastered this entire course. Try to learn at least one new programming related thing every single work day for the rest of your career, as this is the only way to stay relevant in the ever changing field of programming._

# Prerequisites

## Understanding And Discipline
The first and most important rule of truly understanding any subject matter is to [RTFM](https://en.wikipedia.org/wiki/RTFM). Yes, you will never truly understand the subject matter if you lack the discipline to read the manual. Also one must truly understand what one has just learnt to put it into practice, so if the subject matter does not make sense to you after the first time you read it. Then ask a mentor, watch a couple of videos and/or read up on related topics and then re-read the manual until you truly understand the subject matter, even if you have to re-read it a couple of times.

## [Abstraction](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Abstraction)
The function of taking a simple concept and expanding on top of that knowledge to form a more complex concept until it is understood and becomes simple. Then we can take that second, now simple, concept and expand on that to form a more complex concept until it is understood and becomes simple. And then repeating this again and again infinitely until we have uncovered the very fabric of life, physics, mathematics and the universe as a whole.

## [Mathematics](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics): [Fundamentals](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#fundamentals)
- [Numeracy](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#numeracy)
- [Arithmetic](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#arithmetic)

## [Electronics](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics): [Fundamentals](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#fundamentals)

- [Electricity](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#electricity)
- [Circuits](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#circuits)
- [Components](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#components)
- [Resistor](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#resistor)
- [Capacitor](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#capacitor)
- [Transistor](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#transistor)
- [Logic Gate](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#logic-gate)
- [Binary Code](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#binary-code)
- [System Bus](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#system-bus)
- [Machine Code](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics#machine-code)

## Hardware
_todo: https://www.youtube.com/watch?v=p3q5zWCw8J4_

### Keyboard
The Keyboard send information through to a keyboard controller and a AT-Keyboard jack on a AT-mainboard. The keyboard controller is a device that interfaces a keyboard to a computer. This then has a function that when a key is pressed and released it informs the computer. The keyboard controller then raises a interrupt as soon as the data from the keyboard arrives and the CPU can then handle the input. [1# So how does a PS/2 keyboard interface work?](https://www.youtube.com/watch?v=7aXbh9VUB3U&list=WL&index=2&ab_channel=BenEater), [2# PS/2 Keyboard Read Out](https://www.youtube.com/watch?v=waeLQvtQZoU&ab_channel=Slu4) [[Wiki](https://en.wikipedia.org/wiki/Keyboard_controller_(computing))]

### Mouse
As explained with the keyboard above, the mouse works on the same concept. There is a light sensor in the mouse, that then tracks the movement of the mouse on a x-and-y axis. This movement is then represented by light. This light then comes in the form of light and dark spots, which then is converted into binary. Newer mice turns this movement into electronic signals that in turn are used to move the pointer. A interrupt is also triggered by a controller which then gives the input to the CPU to handle, and to preform output, which we as users see. [How the Computer Mouse Works](https://www.youtube.com/watch?v=F8cpLd6KJWI) [[Wiki](https://en.wikipedia.org/wiki/Computer_mouse#Operation)]
### Screen
Video Graphic Array(VGA) was the first introduced display. This receives signals from the video display controller, this signals then forms a display on the VGA interface which we as users then see. This signals are captured through a VGA adapter and the output are seen on the screen. [How VGA Works](https://www.youtube.com/watch?v=5exFKr-JJtg) [[Wiki](https://en.wikipedia.org/wiki/Video_Graphics_Array#Technical_details)]

### Disk
A Disk, or Hard disk drive as known now, is an electro-magnetic data storage device. It stores data magnetically on a rotating platter coated with magnetic material, this then is paired with magnetic heads which read and write the data to the rotating disk. Data is accessed in a random-access manner. The data is stored on the hard drive as strings of bits that converted into magnetic current, and data is read by using a magnetic reader that converts its back to bits. [How do hard drives work?](https://www.youtube.com/watch?v=wteUW2sL7bc) [[Wiki](https://en.wikipedia.org/wiki/Hard_disk_drive)]

### Motherboard
The Motherboard is the backbone of any Computer or digital device. It contains all the slots for the hardware/components that needs to be installed on the motherboard and makes communication between all this components possible through circuits on the board. The motherboard itself has no processing power, this is why it relays on other processors like the CPU and the GPU to do the actual work. The communication between all the components are possible through printed circuits on the board that send and receive signals. [What is a Motherboard](https://www.youtube.com/watch?v=nQIB5qcl3R8) [[Wiki](https://en.wikipedia.org/wiki/Motherboard)]

### Random Access Memory (RAM)
RAM is a temporary memory that can be read and changes at any giving moment. This stores data and machine code. RAM only works when the computer or device has power, as soon as the power is cut all the data on the RAM, that was not stored on your permanent memory like your hard drive, is then lost. The data stored is small amounts of data the CPU and the GPU need to access quickly so the computer runs smoothly. [What Is RAM and What Does It Do?](https://www.youtube.com/watch?v=-aQOv3T7P8E) [[Wiki](https://en.wikipedia.org/wiki/Random-access_memory)]

### Central Processing Unit (CPU)
The CPU is the heart of your computer. This is the electrical circuit that executes all the instructions of a computer program and hardware requests. The CPU performs basic arithmetic, logic, controlling, and input-and-output operations specified by the instructions in the program. After an instruction is executed, the process repeats and the next in line instruction is fetched and executed. It works with a simple fetch, decode and execute operation.[See How a CPU Works](https://www.youtube.com/watch?v=cNN_tTXABUA&ab_channel=InOneLesson) [[Wiki](https://en.wikipedia.org/wiki/Central_processing_unit)]

### Floating-point Unit (FPU)
The FPU is a math coprocessor or single matrix processing unit, meaning that it is part of your computer that specially is designed to carry out operations on floating point numbers. FPUs handle numerical activities identified with floating-point number. Along these lines, when a CPU is told to figure 125 x 16, the condition would be handled as a number activity by the integer processing unit. Nonetheless, if the CPU gets a calculation to figure out 5.051 x 11.0003, it would be sent to the FPU. The operations include addition, subtraction, multiplication, division, and square root. When executing the call from the FPU by the CPU there are three ways of carrying it out, a floating-point library, Add-on FPU, Integrated FPU. The FPU is also known for its multi processing that makes it work faster on a task of floating numbers. [What is Floating-Point Performance?](https://www.youtube.com/watch?v=mNLhcNfUeNE&ab_channel=Techquickie) [[Wiki](https://en.wikipedia.org/wiki/Floating-point_unit)]

### Graphics Processing Unit (GPU)
The GPU is a electronic circuit that is specifically designed to accelerate the creation of images in a frame buffer that then display this to an output device. This means that the graphics card decides how to use the pixels on the screen to create the image. It then sends that information to the monitor through a cable. The GPU also has VRAM, in the process it swops out VRAM for the processing of images, VRAM's purpose is to ensure the even and smooth execution of graphics display. It is mostly used in applications that has to display complex images, textures or rendering 3D structures. [How Do GRAPHICS CARDS Work?](https://www.youtube.com/watch?v=Kgcfj_KV-mo&ab_channel=BasicsExplained%2CH3Vtux) [[Wiki](https://en.wikipedia.org/wiki/Graphics_processing_unit#Terminology)]

## Operating System
An [operating system](https://en.wikipedia.org/wiki/Operating_system) (OS) is [system software](https://en.wikipedia.org/wiki/System_software) that manages computer hardware, software resources, and provides common services for [computer programs](https://en.wikipedia.org/wiki/Computer_program). It is responsible for handling the communication between hardware and software, as well as scheduling and managing the execution of [application software](https://en.wikipedia.org/wiki/Application_software) and [utility software](https://en.wikipedia.org/wiki/Utility_software).

### Basic Input/Output System (BIOS)
The BIOS is an interface that may be used to configure a bunch of hardware parameters of the machine itself.
Including the sequence of disks/drives that the machine will scan for an operating system boot sector loader immediately after its power up sequence (Power-On Self Test).
[BIOS Explained](https://www.youtube.com/watch?v=vsNW4sDj6j0&ab_channel=DellSupport)
[[Wiki](https://en.wikipedia.org/wiki/BIOS)]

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

# Low-Level

## [Mathematics](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics): [Basics](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#basics)

* [Exponents](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#exponents)
* [Roots](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#roots)
* [Fractions](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#fractions)
* [Mixed Numbers](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#mixed-numbers)
* [Simplification](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Mathematics#simplification)

### Statistics
_todo: _

#### Logarithm
_todo: _

#### Big O Notation
_todo: _

## Programming: Binary, Machine and Application Level Programming

### Base-2
_todo: https://www.youtube.com/watch?v=irljV4SFGd4_

### Binary Code
Binary code is a term that most people have heard but very few truly understand it or how and why a computer uses it to execute logic in order to perform specific tasks. It is, with the exception of quantum computers, the only language that electronic devices can understand. So anything to do with computers like data input/output, processing and even drawing on your screen all use binary code to tell the device what to do and when to do it.

### Truth Table
_todo_

### Logic Gate
_todo_

### Half Adder
_todo_

### Full Adder
_todo_

### Interrupt
_todo_

#### Hardware Interrupt
_todo_

#### Software Interrupt
_todo_

### Machine Code
_todo: binary_

### Assembly Code
_todo: translate_

### Compiled Code
_todo: transform_

### Byte Code
_todo: adapter_

### Interpreted Code
_todo: parser_

### Stack vs Heap
_todo: value vs reference type_

### Variables
_todo: types of data_

### Pointers
_todo: memory addressing_

### Conditions
_todo: if, else if, else_

### Loops
_todo: jumping to address_

### Functions
_todo: jumping to address_

### Class
_todo: define variables, functions. Actually implement logic for functions_

### Interface
_todo: define functions. Doesn't actually implement logic for functions only outlines their definitions_

### Inheritance
_todo: polymorphism_

### Package/Library
_todo: collection of routines_

### Framework
_todo: collection of libraries | https://en.wikipedia.org/wiki/Software_framework_

### Integration
_todo: APIs | https://en.wikipedia.org/wiki/API_

### Patterns
_todo: design patterns_

#### Adapter
#### Singleton
#### Observer

## Database

### Relational Database (SQL)
_todo_

### Document Database (NoSQL)
_todo_

### Columnar Database
_todo_

### Wide Column Database
_todo_

### Object-oriented Database
_todo_

### Key-value Database
_todo_

### Hierarchical Database
_todo_

### Graph Database
_todo_

### Time Series Database
_todo_

## Network
_todo: https://www.youtube.com/watch?v=3QhU9jd03a0_

### IP Address
_todo: _

### Packets
_todo: _

### Protocols

#### TCP
_todo: _

#### UDP
_todo: _

### Routers
_todo: _

### Typology
_todo: _

# Mid-Level

## Mathematics: Algebra, Geometry and Trigonometry

* [Distributive Property](https://www.youtube.com/watch?v=VZ0jG3W53nE)
* [Number Patterns](https://youtu.be/vV7C7bXm4VI)

### Algebra
_todo: https://youtu.be/NybHckSEQBI_

## Programming: Methodologies, Frameworks, Paradigms, Practices, Principles and Patterns

## Methodologies
_todo: https://en.wikipedia.org/wiki/Software_development_process_

### Waterfall
_todo: https://www.youtube.com/watch?v=Y_A0E1ToC_I_

### Spiral
_todo: https://www.youtube.com/watch?v=mp22SDTnsQQ_

### Agile
_todo: _

#### Scrum
#### Kanban
#### Scrumban
#### Scaled Agile Framework (SAFe)
_todo: https://www.youtube.com/watch?v=aW2m-BtCJyE_

## Frameworks

### Dynamic Systems Development Method (DSDM)

### Extreme Programming (XP)
_todo: https://www.youtube.com/watch?v=kFM2Vcu-BRo_

### Feature-Driven Development (FDD)
_todo: https://www.youtube.com/watch?v=U_Y4AU-sbL0_

### Rapid Application Development (RAD)
### Rational Unified Process (RUP)

## Paradigms
_todo: https://en.wikipedia.org/wiki/Programming_paradigm_

### Procedural
_todo: https://en.wikipedia.org/wiki/Procedural_programming_

### Object Oriented
_todo: https://en.wikipedia.org/wiki/Object-oriented_programming_

### Functional
_todo: https://en.wikipedia.org/wiki/Functional_programming_

### Logic
_todo: https://en.wikipedia.org/wiki/Logic_programming_

### Mathematical
_todo: https://en.wikipedia.org/wiki/Mathematical_optimization_

### Reactive
_todo: https://en.wikipedia.org/wiki/Reactive_programming_

## Practices

### Defensive Programming
### Prototyping
### Backlogs
### Behaviour-Driven Development (BDD)
### Continuous Integration (CI)
### Cross-Functional Team
### Daily Stand-up / Daily Scrum
### Domain-Driven Design (DDD)
### Iterative And Incremental Development (IID)
### Pair Programming
### Planning Poker
### Refactoring
### Retrospective
### Specification By Example (SBE)
### Story-Driven Development (SDD)
### Test-Driven Development (TDD)
### Timeboxing
### User Story
### Velocity Tracking
### Product Ownership
_todo: https://www.youtube.com/watch?v=502ILHjX9EE_
#### Code Smells
#### Technical Debt
#### Automated Testing
##### Unit
##### Integration
##### End-To-End

## Principles

### You Ain't Gonna Need It (YAGNI)
### Keep It Simple Stupid (KISS)
### S.O.L.I.D
### Don't Repeat Yourself (DRY)
### Write Everything Twice (WET)
### 80/20 Rule (Pareto)

## Patterns

## Database
### Structures
### Queries

## Network
### The Internet
### Domains
### Domain Name Servers (DNS)
### Uniform Resource Locator (URL)
### Hypertext Transfer Protocol (HTTP)
### World Wide Web (WWW)
#### Hypertext Markup Language (HTML)
#### Cascading Style Sheets (CSS)
#### Javascript
#### Web Assembly

# High-Level

## Mathematics
_todo: https://www.youtube.com/watch?v=OmJ-4B-mS-Y_
### Discrete Math
### Linear Algebra
### Calculus

## Programming: Architecture and Management

## Architecture

### Service Oriented Architecture (SOA)
### Monolith
### Modules
### Microservices
### Model-View-Controller (MVC)
### Model-View-ViewModel (MVVM)
### Representational State Transfer (REST)

## Management

### Systems Development Life Cycle (SDLC)
#### Phase 1: Requirement Analysis
#### Phase 2: Feasibility Study
#### Phase 3: Design
#### Phase 4: Coding
#### Phase 5: Testing
#### Phase 6: Deployment
#### Phase 7: Maintenance

### Lean Startup
#### Minimum Viable Product (MVP)

### Bus Factor
### Dilbert Principle
### Ballmer Peak

## Database
### Indexes
_todo: efficiency | will have positive effect on total system load is easy to implement_

### Clusters
_todo: resilience | will have negative effect on total system load_

### Sharding
_todo: load balancing | will have positive effect on total system load is reasonably complex to implement_

### Command Query Responsibility Segregation (CQRS)
_todo: efficiency + load balancing | will have positive effect on total system load but is very complex to implement_

## Network
### Bandwidth
_todo: physical/OS limitations_
### Firewall
### Proxy

## Security

### Open Web Application Security Project (OWASP)
### Exploits
### Cross Site Request Forgery (CSRF)
### Cross Site Scripting (XSS)
### Code Cave
### Memory Leak Exploit
### Distributed Denial Of Service (DDOS)
### Bruteforce Attack
_todo: find sequential data attribute and keep counting up until data is spoofed_
### Injection Attacks
_todo: inject data that may cause system error to return indicating a vulnarability_
### Counter Measures
#### Cross-Origin Resource Sharing (CORS)
#### Non-Sequential Public Identifiers
_todo: don't use sequential identifiers in public facing data, like URLs
#### Hashing
##### SHA512
#### Encryption
##### Bcrypt
##### TLS
#### HTTPS
_todo: remember headers/parameter not encrypt_

# Completion
You should now know around 20% of software theory that you will use 80% of the time, so do continue to learn and grow your knowledge base in both theory and practice. You should have seen by now that your theory knowledge does eventually start contributing towards improving your practical implementations. In the same way that a rocket scientist uses math and simulations to validate concepts before actually spending millions of dollars to build and launch a rocket, we in software also have techniques that we use to maximise the value of our processes to avoid wasting time and money: viability studies, the sprint, KISS, YAGNI, 80/20 rule, agile/scrum, etc.

# Extras

## Topics
- Compression Algorithm
- Sorting Algorithm

## Playlists
- https://www.youtube.com/watch?v=tpIctyqH29Q&list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo&index=2

## Videos
- https://www.youtube.com/watch?v=qmfXyR7Z6Lk
- https://www.youtube.com/watch?v=6avJHaC3C2U
- https://www.youtube.com/watch?v=zIYkol851dU
- https://www.youtube.com/watch?v=bXkewQ7WEdI