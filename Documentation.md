# Documentation
The Intel-8080-Emulator-Base is divided in three main components and one special component, which cover different parts of the emulator.
<br>
Those are the following main components:

## Bus-Component
![Diagram of the Bus-Component](https://raw.githubusercontent.com/poundflag/Intel-8080-Emulator-Base/main/doc/Bus-Component.png)

### What is a bus?
In the context of a computer architecture the bus can be anything, which transfers data from one end to another.
In the case of the Intel 8080 this usually means, that there is a component (f.e. memory) sending data to another component (most of the time the cpu itself).

Luckily the Intel 8080 has an easy architecture, which means there are only two (major) busses we need to focus:
* The address bus that handles all the in- and outgoing addresses to the cpu (f.e. if it needs to write something to memory; the memory address will be delivered via this bus)
* The data bus that has the important data (mostly) directly correlating to the address from the address bus

One important thing to remember is that in an actual cpu those busses will also be handling the I/O from other devices

### What does this Bus-Component do?
The Bus-Component basically does what those busses in an actual Intel 8080 do, just simpler!<br>
Due to this being an emulator and not real hardware I can be a little bit more creative regarding data processing; the emulator iteself doesn't have a data, nor address bus the only way to deliver data is via the four methods in the BusController-class.
1. **readByte** (takes a 16-Bit address) -> Returns the content of the address location, if this location is not mapped it will return 0
2. **writeByte** (takes a 16-Bit address, and 8-Bit data value) -> Writes the data to the designated address location, if this location is not mapped it will do nothing
3. **readWord** (takes a 16-Bit address) -> Does the same as the readByte method, but delivers the first and next data of the location
4. **writeWord** (takes a 16-Bit address, and 8-Bit data value) -> Does the same as the writeByte method, but writes the MSB of the value in the next memory location

### Mapping a component to the BusController
Mapping a component (f.e. a RAM component) to the BusController is pretty easy! You just create a **ChipRegion** object and pass via. the constructor the main-component, which inherits from the adapter class **BusDevice**

**_Example:_** ChipRegion(0, 0xFF, new RAM(0xFF))<br>
(Other examples can be found in the actual test classes)

<br>

## Register-Component
![Diagram of the Register-Component](https://raw.githubusercontent.com/poundflag/Intel-8080-Emulator-Base/main/doc/Registers-Component.png)

### What is a register?
Within the context of processors, registers will be used to temporarily save values in an area, which are independent from memory or I/O. Registers will be necessary, if you f.e. want to perform arithmatic operations.

### What does the Register-Component do?
The Register-Component represents all implemented registers and registerpairs in the Intel 8080. Other classes (such as the instructions) access the registers via. the get() & getFlagRegister() method.<br>
The registers (i.e. _A, B, C, D, E, H, L_) are represented via. an enum class called "Registers::Register".<br>

It is also possible to access the registerpairs from the same controller. This is possible with the methods getRegisterPair() & setRegisterPair()

### What if I want to add a register?
It is not necessary to add a register except if you want to expand on this project to develop for instance a Z80 emulator.

<br>

## IO-Component
![Diagram of the IO-Component](https://raw.githubusercontent.com/poundflag/Intel-8080-Emulator-Base/main/doc/IO-Component.png)

### What are I/O Devices?
### How can i create/add a new I/O Device?
### Why can I only add 256 I/O Devices?

<br>

## Core-Component

### What does the Core-Component hold?
### ALU-Class
### Instructions-Class