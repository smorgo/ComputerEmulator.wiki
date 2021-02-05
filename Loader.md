Our emulated processor has no high-level language support. No BASIC, Pascal, C, BCPL or Logo. If you want to make it do something, you have to write machine code into virtual RAM (or virtual ROM) and tell the processor to execute it.

Early iterations of the project required individual bytes or words of data to be written using discrete memory access instructions. It was fine to test the basic principles, but as the number of tests grew, the need to reduce the effort was very much required.

The answer is the Loader class, supported by some CPU-specific extensions that make it even easier to use.

The Loader class provides a [fluent-API](https://en.wikipedia.org/wiki/Fluent_interface) that uses method chaining to reduce the amount of code you have to write. It maintains a cursor; a pointer into memory that is incremented as you write, so that you don't need to explicitly specify the memory address for each instruction. And it supports the use of labels, so you can refer to specific memory addresses by name, without having to worry about the physical address.

You write valid C# source code, but it reads like 6502 assembly language and the result is to get code into the emulator's memory.

The result is that you can write a 6502 machine code program inside your C# source code like this:

```
using(var _ = mem.Load(0x8000))
{
    _

    // Main program
    .LDA_ABSOLUTE("CharacterBuffer", "LoopStart")
    .BNE("GotCharacter")
    .NOP()
    .NOP()
    .NOP()
    .NOP()
    .JMP_ABSOLUTE("LoopStart")
    .BRK("GotCharacter")

    // ISR
    // Save the registers (P and SP are already saved)
    .PHA("ISR")
    .TXA()
    .PHA()
    .TYA()
    .PHA()

    // Check for keyboard data
    .LDA_ZERO_PAGE("KEYBOARD_STATUS_REGISTER")
    .AND_IMMEDIATE((byte)MemoryMappedKeyboard.StatusBits.KeyUp) // Only interested in KeyUp events
    .BEQ("NoKeyboardCharacter")

    // Copy the new character into the buffer
    .LDA_ZERO_PAGE("KEYBOARD_DATA_REGISTER")
    .STA_ABSOLUTE("CharacterBuffer")

    // Clear the keyboard status bits
    .LDA_IMMEDIATE(0x00)
    .STA_ZERO_PAGE("KEYBOARD_STATUS_REGISTER")

    // Done
    .PLA("NoKeyboardCharacter")
    .TAY()
    .PLA()
    .TAX()
    .PLA()
    .RTI()

    // Data
    .Write(0xE00, 0x00, "CharacterBuffer")

    // Wire up ISR
    .Ref(_cpu.IRQ_VECTOR, "ISR");
}
```

If you know 6502 assembly language, you'll have no trouble working out what's going on, here.

As the Loader has evolved, the code that you write has become cleaner and cleaner. Here's an example of an early version of a test:

![Old version of Hello, World!](images/HelloWorldOld.png)

And here's the same code using the latest (later, at least):

![Old version of Hello, World!](images/HelloWorldNew.png)