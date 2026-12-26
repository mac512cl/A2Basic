# Changelog

## v1.4 – 2026-12-26

- Fixed: after running a system file from A2Basic and going back to the editor, the next Run stopped the computer.
- Fixed: after Compile, the RAM disk of ProDOS (/RAM) could be missing for the program that was started, and after Quit.
- Nothing changed in the compiler or in compiled programs.

## v1.3 – 2026-12-26

- New: compiled programs are much faster. SIEVE takes 3.8 seconds; it was 7.9 with version 1.2, and 67 in Applesoft. Whole numbers have their own 16-bit arithmetic, also in normal variables (without %), and there are own routines for FOR and NEXT, SQR, powers from 1 to 16, HPLOT, and PRINT on the 40-column screen.
- New: SQR and small powers are more exact than in Applesoft: 7^2 is 49, not 49.0000001.
- Changed: Compile makes a system file (SYS) or a binary executable (BIN). The choice for a BAS file with machine language inside is gone.
- Changed: nothing is added to the name of a binary executable; it was `.BIN`. A2Basic does not let it replace the program itself.
- Changed: a compiled program only carries the routines that it uses.
- Changed: there is less room for variables and numbers in the compiler (2,300 bytes; it was 3,500). The new code needed the memory.

## v1.2 – 2026-12-26

- New: long programs. The compiler has no limit of lines any more, and room for many more variables and numbers.
- New: when the result does not fit in the main memory, A2Basic compiles again and leaves the longest statements in Applesoft, until it fits. If it cannot, it says how many bytes there are too many.
- New: the start screen has a check mark at the program that was used last, when more than one is open.
- Changed: the editor keeps memory free to compile. Remarks take no room in the compiled program.
- Changed: Desktop is only in the Windows menu (OA-D). It was in the File menu too.
- Changed: Setup > Printers has the buttons OK and Edit. OK closes the list; Edit, E or a double click changes the printer, and OK there saves it.
- Fixed: Run says when a program is too long for Applesoft. Before, nothing happened.
- Fixed: interface cards for printers are called as their protocol asks, as in A2Works 2.15.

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
