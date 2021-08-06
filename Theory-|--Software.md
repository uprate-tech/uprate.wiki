# Introduction

Welcome to the Uprate Technologies software engineer theory course. This course is for software engineers of any experience level that would like a deeper understanding of how science, hardware, software and business work in tandem to produce valuable software solutions.

_**Note**_:
_This course will simply give you the minimum amount of knowledge needed to connect the dots all the way from electronics to enterprise applications. But since there is more to learn in programming than one could fit into one lifetime, we would still recommend expanding your personal knowledge on each of these topics once you have mastered this entire course. Try to learn at least one new programming related thing every single work day for the rest of your career, as this is the only way to stay relevant in the ever changing field of programming._

# Prerequisites

## Understanding And Discipline
The first and most important rule of truly understanding any subject matter is to [RTFM](https://en.wikipedia.org/wiki/RTFM). Yes, you will never truly understand the subject matter if you lack the discipline to read the manual. Also one must truly understand what one has just learnt to put it into practice, so if the subject matter does not make sense to you after the first time you read it. Then ask a mentor, watch a couple of videos and/or read up on related topics and then re-read the manual until you truly understand the subject matter, even if you have to re-read it a couple of times.

## Abstraction
There is a basic concept, in engineering as a whole, that if you truly understand it will improve your rate of learning as well as your abilities to digest not just complex programs but complex systems in any form. That concept is called abstraction, and a very basic example of this concept is the English language. So simply put, abstraction is the idea of simple systems being built on top of each other to form a more complex system every time. But the opposite is also true and we can breakdown, most complex systems, into a series of smaller easier to digest topics.

### Alphabet/Letters
So in our example of the English language the alphabet, or letters, would be the foundation system. Letters on their own don't mean much, in fact we can't even use letter for basic caveman level communication.

### Words
We create a second more complex system by grouping a bunch of letters together in a specific sequence to form words. This more complex system allows us to reference objects, actions, etc. which now enables a basic caveman level of communication.

### Sentences
We create a third more complex system by grouping a bunch of words together in a specific sequence, separated by spaces and including punctuation, to form sentences. Sentences are short stories around objects, actions, etc. which brings context to a situation. This situational context now enables us to effectively communicate, transfer knowledge and understand subject matter around a topic. Allowing us to level up the complexity yet again.

### Sarcasm
Sarcasm is the next level of abstraction whereby we answer a question with a statement that is obviously false in order to highlight the foolishness of the question itself, thereby implicitly and ironically answering the question. As an example, if someone asks if you "Need help carrying a fridge?" when you very clearly are struggling and need their immediate help, you would sarcastically reply "No thanks. I have always wondered what it would be like to be crushed by a fridge, and now I get to find out!". Now this is starting to become a lot more complex, and without first understanding letters, words and sentences there is no way you would be able to grasp sarcasm.

### Result
So as you can see each step when starting from the foundation and working forward (letters, words, sentences, sarcasm) is pretty simple on its own. But now try to work backwards and see how much more complex the subject matter becomes. This is the nature of any abstract concept, it is always best to break the complex subject matter down into smaller, easier to digest, components. Granted this is not always pragmatic in practice I would highly recommend it whenever pragmatically possible.

## Mathematics: Numeracy and Arithmetic

### [Numeracy](https://www.youtube.com/watch?v=zTlR9amvk1U)

* [Place Value (Base-10)](https://youtu.be/T5Qf0qSSJFI)
* [Decimal Place Value](https://youtu.be/KG6ILNOiMgM)
* [Rounding](https://youtu.be/fd-E18EqSVk)

### [Arithmetic](https://youtu.be/IwW0GJWKH98)

* [Addition](https://www.youtube.com/watch?v=mAvuom42NyY)
* [Subtraction](https://www.youtube.com/watch?v=Y6M89-6106I)
* [Multiplication](https://www.youtube.com/watch?v=FJ5qLWP3Fqo)
* [Division](https://www.youtube.com/watch?v=KGMf314LUc0)
* [Order Of Operations](https://www.youtube.com/watch?v=dAgfnK528RA)
* [Decimal Arithmetic](https://youtu.be/kwh4SD1ToFc)

## Electronics

A computer system is built using electronic components so as a foundation we should completely understand how electronic components function in order to understand how software truly works. Once we have this foundation knowledge more complex topics like physical limits on network bandwidth, RAM size, Disk size and structure, etc will make more sense. And you will even find that questions from topics further down the chain can be answered by yourself using this foundation level knowledge. It is truly an empowering feeling once you reach this level of understanding. It is no longer about asking a mentor, senior or refering to stackoverflow but instead, more a question of how much time and effort you are will to spend in order to tumble through the rabbit hole yourself.

### Electricity
Programming at its core is simply the ability to control the flow of electricity to achieve a specific result, so it is very important to have a clear understanding of what electricity is and how it works. [What is electricity?](https://www.youtube.com/watch?v=ru032Mfsfig) [[Wiki](https://en.wikipedia.org/wiki/Electricity)]

### Circuits
It is important to understand how the flow of electricity is contained, such a contained/closed electric system is known as an electrical circuit. [Electrical Circuit](https://www.youtube.com/watch?v=k7aPL5cnYsM) [[Wiki](https://en.wikipedia.org/wiki/Electronic_circuit)]

### Components
To force contained electricity to actually do something useful we need components that can manipulate the flow of the electricity through the circuit. [A simple guide to electronic components](https://www.youtube.com/watch?v=6Maq5IyHSuc) [[Wiki](https://en.wikipedia.org/wiki/Electronic_component)]

### Capacitor
The capacitor is very commonly used in all types of electronic circuits, both for smoothing power interruptions as well as storing a data bit, in the form of an electric charge, for a short time. [Capacitors Explained](https://www.youtube.com/watch?v=X4EUwTwZ110) [[Wiki](https://en.wikipedia.org/wiki/Capacitor)]

### Transistor
The most common component used in computer systems is the transistor, and the reason for this is it's ability to quickly turn on and off based on an input signal. [Transistors Explained](https://www.youtube.com/watch?v=J4oO7PT_nzQ) [[Wiki](https://en.wikipedia.org/wiki/Transistor)]

### Logic Gate (Intro)
We can connect multiple transistors in specific ways to control the flow of electricity given signals onto the appropriate transistor base pins, connecting transistors in this way is known as a logic gate. There are many different types of logic gates, but for now, I just want you to focus on understanding the AND gate in particular. [Making logic gates from transistors](https://www.youtube.com/watch?v=sTu3LwpF6XI) [[Wiki](https://en.wikipedia.org/wiki/AND_gate)]

### Binary Code (Intro)
In order to control the flow of the electricity in an electronic circuit we send instructions to the hardware which opens or closed specific electric pathways, using transistors, in order to do a task or even to represent a specific number in a sequence that the computer can understand. This is why binary code is often referred to as machine code/language since it is what all electronic devices us and understand, with the exception of quantum computers. [Why Do Computers Use 1s and 0s?](https://www.youtube.com/watch?v=Xpk67YzOn5w) [[Wiki](https://en.wikipedia.org/wiki/Binary_code)]

### System Bus
We can connect multiple logic gates in specific ways to control the flow of electricity in and out of multiple circuits, which is more commonly known as a system bus. A system bus is made up three parts, namely the: address bus, data bus and control bus. The address bus selects the target circuit containing the required logic (divide). The data bus sets the values for the target circuit's logic (dividend number and divisor number). The control bus tells the target circuit to execute its logic (to divide the dividend number by the divisor number and return the result) and then signal back once the logic has been executed so that we may retrieve the result/error. This is the foundation of how RAM stores/retrieves data and how the CPU executes a specific command and retrieves the result/error. [Registers and RAM](https://www.youtube.com/watch?v=fpnE6UAfbtU&list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo&index=7) [[Wiki](https://en.wikipedia.org/wiki/System_bus)]

### Machine Code (Intro)
_todo: how the circuits execute programming logic | https://youtu.be/FZGugFqdr60_

## Hardware
_todo: https://www.youtube.com/watch?v=p3q5zWCw8J4_

### Keyboard
_todo_

### Mouse
_todo_

### Screen
_todo_

### Disk
_todo_

### Motherboard
_todo_

### Random Access Memory (RAM)(
_todo_

### Central Processing Unit (CPU)
_todo_

### Floating-point Unit (FPU)
_todo_

### Graphics Processing Unit (GPU)
_todo_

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

## Mathematics: Exponents, Roots, Fractions and Simplification

* [Exponents](https://youtu.be/-zUmvpkhvW8)
* [Roots](https://youtu.be/B4zejSI8zho)
* [Fractions](https://youtu.be/CA9XLJpQp3c)
  * [Equivalency](https://youtu.be/qDc_-GTipBk)
  * [Fractions Are Division]()
  * [Types Of Fractions](https://youtu.be/17IgK9b6P2M)
  * [Fractions and Decimals](https://youtu.be/Mst8iZjIpFE)
  * [Converting Base-10 Fraction](https://youtu.be/_jcW-ZgpRbM)
  * [Converting Any Fraction](https://youtu.be/Tceuvg9vjyc)
  * [Comparing Fractions](https://youtu.be/KNdUJQ_qd4U)
* Fraction Arithmetic
  * [Multiplication](https://youtu.be/qmfXyR7Z6Lk)
  * [Addition and Subtraction](https://youtu.be/5juto2ze8Lg)
  * Common Denominator
    * [Easiest Common Denominator (ECD)](https://youtu.be/N-Y0Kvcnw8g)
    * [Least Common Denominator (LCD)](https://youtu.be/pZEmFSP3Z0I)
* Simplification
  * [Factoring](https://youtu.be/0NvLtTwnUHs)
  * [Prime Factorization](https://youtu.be/XGbOiYhHY2c)
  * [Simplifying Fractions](https://youtu.be/AtBUQH8Tkqc)
  * [Conventions](https://youtu.be/2mejAHKMBiM)
  * [Scientific Notation](https://youtu.be/bXkewQ7WEdI)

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
- Compression

## Playlists
- https://www.youtube.com/watch?v=tpIctyqH29Q&list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo&index=2

## Videos
- https://www.youtube.com/watch?v=qmfXyR7Z6Lk
- https://www.youtube.com/watch?v=6avJHaC3C2U
- https://www.youtube.com/watch?v=zIYkol851dU
- https://www.youtube.com/watch?v=bXkewQ7WEdI