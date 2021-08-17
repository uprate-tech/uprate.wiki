# Hardware
_todo: https://www.youtube.com/watch?v=p3q5zWCw8J4_
also read up on [electronics](https://github.com/uprate-tech/uprate/wiki/Theory-%7C-Electronics) first

## Fundamentals

### Keyboard
The Keyboard send information through to a keyboard controller and a AT-Keyboard jack on a AT-mainboard. The keyboard controller is a device that interfaces a keyboard to a computer. This then has a function that when a key is pressed and released it informs the computer. The keyboard controller then raises a interrupt as soon as the data from the keyboard arrives and the CPU can then handle the input. [1# So how does a PS/2 keyboard interface work?](https://www.youtube.com/watch?v=7aXbh9VUB3U&list=WL&index=2&ab_channel=BenEater), [2# PS/2 Keyboard Read Out](https://www.youtube.com/watch?v=waeLQvtQZoU&ab_channel=Slu4) [[Wiki](https://en.wikipedia.org/wiki/Keyboard_controller_(computing))]

### Mouse
As explained with the keyboard above, the mouse works on the same concept. There is a light sensor in the mouse, that then tracks the movement of the mouse on a x-and-y axis. This movement is then represented by light. This light then comes in the form of light and dark spots, which then is converted into binary. Newer mice turns this movement into electronic signals that in turn are used to move the pointer. A interrupt is also triggered by a controller which then gives the input to the CPU to handle, and to preform output, which we as users see. [How the Computer Mouse Works](https://www.youtube.com/watch?v=F8cpLd6KJWI) [[Wiki](https://en.wikipedia.org/wiki/Computer_mouse#Operation)]

### Display
Video Graphic Array(VGA) was the first introduced display. This receives signals from the video display controller, this signals then forms a display on the VGA interface which we as users then see. This signals are captured through a VGA adapter and the output are seen on the screen. [How VGA Works](https://www.youtube.com/watch?v=5exFKr-JJtg) [[Wiki](https://en.wikipedia.org/wiki/Video_Graphics_Array#Technical_details)]

### Disk
A Disk, or Hard disk drive as known now, is an electro-magnetic data storage device. It stores data magnetically on a rotating platter coated with magnetic material, this then is paired with magnetic heads which read and write the data to the rotating disk. Data is accessed in a random-access manner. The data is stored on the hard drive as strings of bits that converted into magnetic current, and data is read by using a magnetic reader that converts its back to bits. [How do hard drives work?](https://www.youtube.com/watch?v=wteUW2sL7bc) [[Wiki](https://en.wikipedia.org/wiki/Hard_disk_drive)]

### Motherboard
The Motherboard is the backbone of any Computer or digital device. It contains all the slots for the hardware/components that needs to be installed on the motherboard and makes communication between all this components possible through circuits on the board. The motherboard itself has no processing power, this is why it relays on other processors like the CPU and the GPU to do the actual work. The communication between all the components are possible through printed circuits on the board that send and receive signals. [What is a Motherboard](https://www.youtube.com/watch?v=nQIB5qcl3R8) [[Wiki](https://en.wikipedia.org/wiki/Motherboard)]

### Random Access Memory (RAM)
RAM is a temporary memory that can be read and changes at any giving moment. This stores data and machine code. RAM only works when the computer or device has power, as soon as the power is cut all the data on the RAM, that was not stored on your permanent memory like your hard drive, is then lost. The data stored is small amounts of data the CPU and the GPU need to access quickly so the computer runs smoothly. [What Is RAM and What Does It Do?](https://www.youtube.com/watch?v=-aQOv3T7P8E) [[Wiki](https://en.wikipedia.org/wiki/Random-access_memory)]

### Instruction Set Architectures
An instruction set is the layer of physical components that are set out in such a way that a program may utilise in order to execute useful electronic circuits to do a sequence of operations in order to form complex behaviour in the computer.
[Instruction Set Architectures](https://www.youtube.com/watch?v=1KTW32xSs_k) [[Wiki](https://en.wikipedia.org/wiki/Instruction_set_architecture)]

### Central Processing Unit (CPU)
The CPU is the heart of your computer. This is the electrical circuit that executes all the instructions of a computer program and hardware requests. The CPU performs basic arithmetic, logic, controlling, and input-and-output operations specified by the instructions in the program. After an instruction is executed, the process repeats and the next in line instruction is fetched and executed. It works with a simple fetch, decode and execute operation. [#1 The Central Processing Unit (CPU)](https://www.youtube.com/watch?v=FZGugFqdr60), [#2 See How a CPU Works](https://www.youtube.com/watch?v=cNN_tTXABUA&ab_channel=InOneLesson) [[Wiki](https://en.wikipedia.org/wiki/Central_processing_unit)]

### Floating-point Unit (FPU)
The FPU is a math coprocessor or single matrix processing unit, meaning that it is part of your computer that specially is designed to carry out operations on floating point numbers. FPUs handle numerical activities identified with floating-point number. Along these lines, when a CPU is told to figure 125 x 16, the condition would be handled as a number activity by the integer processing unit. Nonetheless, if the CPU gets a calculation to figure out 5.051 x 11.0003, it would be sent to the FPU. The operations include addition, subtraction, multiplication, division, and square root. When executing the call from the FPU by the CPU there are three ways of carrying it out, a floating-point library, Add-on FPU, Integrated FPU. The FPU is also known for its multi processing that makes it work faster on a task of floating numbers. [What is Floating-Point Performance?](https://www.youtube.com/watch?v=mNLhcNfUeNE&ab_channel=Techquickie) [[Wiki](https://en.wikipedia.org/wiki/Floating-point_unit)]https://www.youtube.com/watch?v=FZGugFqdr60

### Graphics Processing Unit (GPU)
The GPU is a electronic circuit that is specifically designed to accelerate the creation of images in a frame buffer that then display this to an output device. This means that the graphics card decides how to use the pixels on the screen to create the image. It then sends that information to the monitor through a cable. The GPU also has VRAM, in the process it swaps out VRAM for the processing of images, VRAM's purpose is to ensure the even and smooth execution of graphics display. It is mostly used in applications that has to display complex images, textures or rendering 3D structures. [How Do GRAPHICS CARDS Work?](https://www.youtube.com/watch?v=Kgcfj_KV-mo&ab_channel=BasicsExplained%2CH3Vtux) [[Wiki](https://en.wikipedia.org/wiki/Graphics_processing_unit#Terminology)]