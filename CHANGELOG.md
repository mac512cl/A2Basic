# Changelog

## v1.1 – 2026-12-26

- New: Compile asks what to make: an Applesoft program (BAS), a ProDOS application (SYS, `NAME.SYSTEM`), or a machine code subroutine (BIN) at an address that you choose.
- New: applications run without BASIC.SYSTEM. They have their own ProDOS commands, and go back to the editor when it started them.
- New samples: PRIMES (a subroutine) and PRIMES.MAIN (the program that uses it).
- Changed: the compiler accepts at most 1,200 lines; it was 1,500. The new functions needed the memory.
- Fixed: a compiled program showed question marks on the screen when INPUT read from a file.

## v1.0 – 2026-12-26

- First version.
- Editor for Applesoft programs, with automatic line numbers, renumbering, find and replace, undo, clipboard and printing.
- Run with BASIC.SYSTEM and return to the editor, on the line with the error.
- Compiler from Applesoft to 6502, on the Apple II.
- Open programs come back after a program hangs or the computer is switched off while a program runs.
- Disk images of 32 MB, 800K and 140K, with six sample programs.
