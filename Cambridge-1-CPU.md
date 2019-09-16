The Cambridge-1 is a 4-bit 7400 series based CPU. It features a 4-bit word size, blinkenlights-a-plenty, and some (slightly naughty) Arduino based cheating to virtualise the control unit. It also contains an 8-bit data and address bus with some instruction set tricks to perform 8-bit operations as well. All this at a whopping clock speed of 40Hz too.

![](https://arith-matic.com/notebook/img/7400-cpu/7400-cpu-1.jpg)

## **Some useful information:**

* [Instruction Set](https://github.com/arith-matic/cambridge-1/blob/master/docs/Cambridge-1%20Instruction%20Set.pdf)
* [System Architecture](https://github.com/arith-matic/cambridge-1/blob/master/docs/Cambridge-1%20Architecture.pdf)
* [Cambridge-1 @ RCF19 Write Up](https://arith-matic.com/notebook/4bit-7400-homebrew-computer-cpu)
* [Cambridge-1 Introduction Video](https://www.youtube.com/watch?v=PxbB8vK6Imk)
* Simulator / Assembler. Coming soon...

## Future plans (in no particular order):

* Addition of Adafruit SD Card module to enable uploading of software to the machine.
* Expansion of address path to 12bit.
* Development of simulator + assembler.
* De-virtualisation of control unit
* Inclusion of instruction set expander through control unit.
* Expansion of I/O to include 1 x 4-bit input and 3 x 4-bit output.

## Basic software:

* [4-bit Accumulation](https://github.com/arith-matic/cambridge-1/wiki/Basic-4-bit-Accumulation)
* [8-bit addition](https://github.com/arith-matic/cambridge-1/wiki/Basic-8-bit-Accumulation)
* Larson Scanner (to be added)

## Sharing and licencing:
The aim of the Cambridge-1 CPU is to provide an open source hardware project for those interested in CPU design. The hardware presented in these pages is currently © ARITH-MATIC. However, the application of an open source license is currently pending (once I've decided which is best! :).