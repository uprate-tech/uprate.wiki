# Electronics

A computer system is built using electronic components so as a foundation we should completely understand how electronic components function in order to understand how software truly works. Once we have this foundation knowledge more complex topics like physical limits on network bandwidth, RAM size, Disk size and structure, etc will make more sense. And you will even find that questions from topics further down the chain can be answered by yourself using this foundation level knowledge. It is truly an empowering feeling once you reach this level of understanding. It is no longer about asking a mentor, senior or refering to stackoverflow but instead, more a question of how much time and effort you are will to spend in order to tumble through the rabbit hole yourself.

## Fundamentals

### Electricity
Programming at its core is simply the ability to control the flow of electricity to achieve a specific result, so it is very important to have a clear understanding of what electricity is and how it works. [What is electricity?](https://www.youtube.com/watch?v=ru032Mfsfig) [[Wiki](https://en.wikipedia.org/wiki/Electricity)]

### Circuits
It is important to understand how the flow of electricity is contained, such a contained/closed electric system is known as an electrical circuit. [Electrical Circuit](https://www.youtube.com/watch?v=k7aPL5cnYsM) [[Wiki](https://en.wikipedia.org/wiki/Electronic_circuit)]

### Components
To force contained electricity to actually do something useful we need components that can manipulate the flow of the electricity through the circuit. [A simple guide to electronic components](https://www.youtube.com/watch?v=6Maq5IyHSuc) [[Wiki](https://en.wikipedia.org/wiki/Electronic_component)]

### Resistor
_todo_

### Capacitor
The capacitor is very commonly used in all types of electronic circuits, both for smoothing power interruptions as well as storing a data bit, in the form of an electric charge, for a short time. [Capacitors Explained](https://www.youtube.com/watch?v=X4EUwTwZ110) [[Wiki](https://en.wikipedia.org/wiki/Capacitor)]

### Transistor
The most common component used in computer systems is the transistor, and the reason for this is it's ability to quickly turn on and off based on an input signal. [Transistors Explained](https://www.youtube.com/watch?v=J4oO7PT_nzQ) [[Wiki](https://en.wikipedia.org/wiki/Transistor)]

### Logic Gate
We can connect multiple transistors in specific ways to control the flow of electricity given signals onto the appropriate transistor base pins, connecting transistors in this way is known as a logic gate. There are many different types of logic gates, but for now, I just want you to focus on understanding the AND gate in particular. [Making logic gates from transistors](https://www.youtube.com/watch?v=sTu3LwpF6XI) [[Wiki](https://en.wikipedia.org/wiki/AND_gate)]

### Binary Code
In order to control the flow of the electricity in an electronic circuit we send instructions to the hardware which opens or closed specific electric pathways, using transistors, in order to do a task or even to represent a specific number in a sequence that the computer can understand. This is why binary code is often referred to as machine code/language since it is what all electronic devices us and understand, with the exception of quantum computers. [Why Do Computers Use 1s and 0s?](https://www.youtube.com/watch?v=Xpk67YzOn5w) [[Wiki](https://en.wikipedia.org/wiki/Binary_code)]

### System Bus
We can connect multiple logic gates in specific ways to control the flow of electricity in and out of multiple circuits, which is more commonly known as a system bus. A system bus is made up three parts, namely the: address bus, data bus and control bus. The address bus selects the target circuit containing the required logic (divide). The data bus sets the values for the target circuit's logic (dividend number and divisor number). The control bus tells the target circuit to execute its logic (to divide the dividend number by the divisor number and return the result) and then signal back once the logic has been executed so that we may retrieve the result/error. This is the foundation of how RAM stores/retrieves data and how the CPU executes a specific command and retrieves the result/error. [Registers and RAM](https://www.youtube.com/watch?v=fpnE6UAfbtU&list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo&index=7) [[Wiki](https://en.wikipedia.org/wiki/System_bus)]

### Integrated Circuit (IC)
Engineers quickly found that electric circuits started growing to massive sizes and most of it seemed to contain patterns within. So emerged the idea of mass producing reusable circuits as blocks, a.k.a integrated circuits, and then just linking up multiple of these blocks to form fully functional logic circuits which reduced size, reduced cost and increase time to deliver.
[Integrated Circuits & Moore's Law](https://www.youtube.com/watch?v=6-tKOHICqrI) [[Wiki](https://en.wikipedia.org/wiki/Integrated_circuit)]

### Breadboard
Since breadboards are used very often in electronics explanations it is very advantageous to know how they work. [How to Use a Breadboard](https://www.youtube.com/watch?v=6WReFkfrUIk) [[Wiki](https://en.wikipedia.org/wiki/Breadboard)]

### Instruction Set Architectures
An instruction set is the layer of physical components that are set out in such a way that a program may utilise in order to execute useful electronic circuits to do a sequence of operations in order to form complex behaviour in the computer.
[Instruction Set Architectures](https://www.youtube.com/watch?v=1KTW32xSs_k) [[Wiki](https://en.wikipedia.org/wiki/Instruction_set_architecture)]