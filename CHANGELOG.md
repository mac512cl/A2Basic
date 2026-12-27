# Changelog

## v1.8 – 2026-12-27

- New: Compile can make a relocatable binary executable: BLOAD can put it at any address that ends in 00, and it still works. The one with a fixed address is as before.
- New: Save As, and the other dialogs where you give a file name, show the folders and files in a list, as Open does, with the name below. You do not need another window to choose the folder.
- New: the lists in Open, Save As and the other dialogs have a complete scroll bar: arrows, a track and a thumb that you can drag.
- New: when a binary executable is ready, A2Basic shows where it goes in memory, for example $6000-$7A3F.
- Changed: DHGR5 is the new word for double high resolution in black and white. It was DHGR 560. DHGR does not take a number any more.
- Changed: A2B programs from versions 1.5 to 1.7 that have DHGR 560 or DHGR 140 change to DHGR5 or DHGR when they are opened. Save them to keep the change. Versions before this one do not know DHGR5.
- Changed: Compile shows From: and To: only for a binary executable.
- Fixed: in 1.7 the message that a program is ready showed its folder too.

## v1.7 – 2026-12-27

- New: the editor shows the commands and functions of Applesoft in bold, also while you type. What is in quotes, or after REM or DATA, stays normal. In A2B programs the words for graphics are bold too.
- New: bold shows what Applesoft will read, so it also finds a word hidden in the name of a variable: SCORE has OR.
- New: the last line of the window says what kind of program it is: BAS or A2B.
- Fixed: Compile says when the disk is full. Before, it only said that the disk could not be read or written.

## v1.6 – 2026-12-27

- New: Compile proposes the name of the program with `.BIN` at the end for a binary executable. ProDOS cannot have two files with the same name in a folder, even when their types are different.
- Changed: names have at most 15 letters in ProDOS. If the name would be longer with `.BIN` or `.SYSTEM`, A2Basic says so and proposes a shorter one, which can be changed. Before, `.SYSTEM` shortened it without a message.
- Changed: the sample PRIMES.MAIN uses PRIMES.BIN; it was COUNTER.

## v1.5 – 2026-12-26

- New: A2B programs (ProDOS type $F2), Applesoft with words to draw in high and double high resolution. Normal programs (BAS) do not change.
  - DHGR (140 by 192 in 16 colors) and DHGR 560 (560 by 192 in black and white).
  - RECT, CIRCLE (also ellipses) and BOX (a box in three dimensions), and FILL before each of them. They work in HGR, HGR2 and DHGR.
  - HCOLOR= and HPLOT work in double high resolution too.
  - They run in the real Applesoft, and compile to a system file or a binary executable.
- New: Program > A2B Graphics turns the new words on and off for a program.
- New sample: SHAPES.
- Fixed: CATALOG with a path did not work in a compiled system file.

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
