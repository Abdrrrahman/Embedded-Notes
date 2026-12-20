# Embedded-Notes

Welcome to **Embedded-Notes**! This repository is a comprehensive personal documentation of my journey learning Embedded Systems. It started with **AVR Processors** and has grown to cover the wider picture: **C/Embedded C, Modern C++, Data Structures, core Embedded Systems concepts, AVR (Atmel), PIC (Microchip), and ARM**. It moves from programming foundations to low-level hardware interfacing and, eventually, real-time systems.

> ⚠️ **Note:** This repository is a work in progress and represents my personal learning curve. It may contain mistakes or areas that can be optimized. Additionally, **some parts of these notes have been AI/LLM refined or refactored** to ensure better formatting alignment and improved grammar. Contributions, corrections, and improvements from the community are highly welcome!

---

## Curriculum

### 1. C & Embedded C
This section covers foundational C programming concepts tailored for embedded systems development, plus a short note on Modern C++.

- [Part 1: Basic Syntax](C-Embedded_C/1.%20Basic%20Syntax.md)
- [Part 2: Bitmasking and Shifting](C-Embedded_C/2.%20Bitmasking%20and%20Shifting.md)
- [Part 3: Promotion](C-Embedded_C/3.%20Promotion.md)
- [Part 4: Condition Flow](C-Embedded_C/4.%20Condition%20flow.md)
- [Part 5: Functions and Modularity](C-Embedded_C/5.%20Functions%20and%20Modularity.md)
- [Part 6: Memory Management](C-Embedded_C/6.%20Memory%20Management.md)
- [Part 7: Compilation Process](C-Embedded_C/7.%20Compilation%20Process.md)
- [Part 8: Pre-Processor Directives](C-Embedded_C/8.%20Pre-Processor%20Directives.md)
- [Part 9: Pointers and Endianness](C-Embedded_C/9.%20Pointers%20and%20Endianness.md)
- [Part 10: Arrays](C-Embedded_C/10.%20Arrays.md)
- [Part 11: Strings](C-Embedded_C/11.%20Strings.md)
- [Part 12: Strings Methods](C-Embedded_C/12.%20Strings%20Methods.md)
- [Part 13: User-Defined Datatypes](C-Embedded_C/13.%20User-Defined%20Datatypes.md)
- [Part 14: Dynamic Memory](C-Embedded_C/14.%20Dynamic%20Memory.md)
- [Part 15: SOAC, MISRA C and Advanced Functions Topics](C-Embedded_C/15.%20SOAC,%20MISRA%20C%20and%20Advanced%20Functions%20Topics.md)
- [Bonus: Modern C++](C-Embedded_C/Modern_Cpp.md)

### 2. Linear Data Structures and Sorting Algorithms (DSA)
*Core data structures suited for constrained environments.*

- [DS Part 1: Data Structures Introduction](DSA/1.%20Intro.md)
- [DS Part 2: Linked List](DSA/2.%20Linked%20List.md)
- [DS Part 3: Stack](DSA/3.%20Stack.md)
- [DS Part 4: Queue](DSA/4.%20Queue.md)

**Algorithms:** To be Added.

### 3. Embedded Systems Concepts
*The big-picture fundamentals: how embedded systems work and what a processor actually does.*

- [Part 1: Basic Concepts](Embedded%20Systems%20Concepts/1.%20Basic%20Concepts.md)
- [Part 2: The Processor and the Instruction Life Cycle](Embedded%20Systems%20Concepts/2.%20The%20Processor%20and%20the%20Instruction%20Life%20Cycle.md)

### 4. Interfacing
*Deep dive into peripherals, registers, GPIO configuration, drivers, interrupts, and hardware modules.*

#### Atmel's Processors (AVR)
- [Part 1: Intro, DIO Driver](Interfacing/Atmel%27s%20Processors/1.%20Intro,%20DIO%20Driver.md)
- [Part 3: Led, Batteries, GPRs, SREG, delay](Interfacing/Atmel%27s%20Processors/3.%20Led,%20Batteries,%20GPRs,%20SREG,%20delay.md)
- [Part 4: Autosar, Led driver, buzzer driver, Button driver, Input Pull Up](Interfacing/Atmel%27s%20Processors/4.%20Autosar,%20Led%20driver,%20buzzer%20driver,%20Button%20driver,%20Input%20Pull%20Up.md)
- [Part 5: Fuses, Clock and Toolchain](Interfacing/Atmel%27s%20Processors/5.%20Fuses,%20Clock%20and%20Toolchain.md)
- [Part 6: Seven Segment & BCD Drivers](Interfacing/Atmel%27s%20Processors/6.%20Seven%20Segment%20%26%20BCD%20Drivers.md)
- [Part 7: Startup Code & Relays](Interfacing/Atmel%27s%20Processors/7.%20Startup%20Code%20%26%20Relays.md)
- [Part 8: EEPROM](Interfacing/Atmel%27s%20Processors/8.%20EEPROM.md)
- [Part 9: Interrupts](Interfacing/Atmel%27s%20Processors/9.%20Interrupts.md)
- [Part 10: LCD](Interfacing/Atmel%27s%20Processors/10.%20LCD.md)
- [Part 11: Keypad](Interfacing/Atmel%27s%20Processors/11.%20Keypad.md)

*Timers and communication protocols (UART, SPI, I2C) to be Added.*

#### Microchip's Processors (PIC)
- [Overview: PIC18F452 Hardware](Interfacing/Microchip%27s%20Processors/1.%20PIC18F452%20Hardware.md)

### 5. ARM Interfacing
*Architectural concepts first, then reverse engineering them into something that finally makes sense.*

- [Part 1: Boring Architectural Concepts](ARM%20Interfacing/1.%20Boring%20Architectural%20Concepts.md)
- [Part 2: Reverse Engineering those Boring Architectural Concepts](ARM%20Interfacing/2.%20Reverse%20Engineering%20those%20Boring%20Architectural%20Concepts.md)

### 6. RTOS (Real-Time Operating Systems)
*Task scheduling, synchronization primitives, and resource management on embedded microcontrollers.*

To be Added

### 7. Testing
*Unit testing, debugging methodologies, and code verification strategies for reliable hardware performance.*

To be Added

---

## Contributing
Since these notes are part of an ongoing learning process, **contributions are deeply appreciated!** If you spot a technical inaccuracy, a typo, or want to expand a section with better examples:
1. **Fork** the repository.
2. Create a new branch (`git checkout -b feature/ImprovedNotes`).
3. Make your corrections or enhancements.
4. Commit your changes (`git commit -m 'Fix: Corrected index alignment in Part 11'`).
5. Push to the branch (`git push origin feature/ImprovedNotes`).
6. Open a **Pull Request**.

---

## 📄 License

This repository is licensed under the **MIT License**. Feel free to use, modify, and distribute these notes for educational purposes. See the [LICENSE](LICENSE.md) file for more details.