# Welcome to the ComputerEmulator wiki!

As usual, most of the effort spent on this project is going into cutting, testing and re-cutting code. Documentation is currently something of an afterthought, but there's quite a lot to say and this is the right place to say it.

The core of this project is the CPU Emulator. That's no surprise, as the CPU is the core of most computer projects; especially an emulator.

## Processor Emulations
Here's is an exhaustive list of the CPU models that are implemented:
1. [MOS Technology 6502](Processor_6502)

Yes, that's it. It's the processor I grew up with. Of course, I'm hoping to support a range of different processors. Adding support for anything other than 8-bit processors with memory-mapped I/O might require some significant refactoring, but I'm hoping to at least be able to add a Zilog Z80 implementation in the future.

## Memory-Mapped I/O
* Virtualisation of the [Address Bus](Address_Bus)
* Virtual remote [Display Adapter](Display_Adapter)
* Virtual remote [Keyboard](Keyboard)

## Programming the Emulator
The virtual 6502 processor is programmed by writing 6502 machine code instructions into memory, telling the processor where the executable code starts, and resetting it. The project does not yet have an assembler, so you write code in C# to load the relevant bytes into the virtual memory space. Machine code programming is hard, but I've written an abstraction layer to make it much easier. So much so, that I don't think Assembly language is significantly easier. I'm quite proud of the way the 6502 code seems to inline so nicely into C# source code.

Head over to the [Loader](Loader) page to learn more.

Fortunately, you can [Save](Save) and [Load](Load) your programs to and from disk.
 
## Running the Emulator

If you're here, hoping to install and run the emulator, you're going to be somewhat disappointed. In these early stages, the focus is very much on the development of the emulator. The only way to run it at the moment is to fire up the solution in a development environment and to run some or all of the numerous unit tests.

## Developing the Emulator

This is more like it! Download (or clone) the code, fire up the development tools and get coding!

The project is opinionated. It may not be developed in the best possible way, but it's my way and I like it :)

The code is written using [Microsoft's .NET Core](https://dotnet.microsoft.com/download).
The IDE I'm using is [Visual Studio Code](https://code.visualstudio.com/) (is it really an IDE?). It might not be as rich as Visual Studio, but I want to make the project as accessible as possible and it's intended to be entirely cross-platform. Indeed, I'm developing almost exclusively on a Mac; though I will test on Windows and Linux, soon.

## Testing the Emulator
Most of the exercise the emulator currently gets is by writing and running unit tests. I selected NUnit as my unit testing framework of choice. No real reason; I did say it was opinionated. I've had no issues with it, yet.

I'm aiming for a very high level of test coverage. Unlike many applications that I work on on a day-to-day basis, achieving a high level of test coverage is pretty easy. At the time of writing, the code coverage is greater than 96% and I have a list of missing unit tests!

* [Unit Testing](Unit_Testing)
* [Code Coverage](Code_Coverage)