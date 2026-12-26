# A2Basic 1.4: User Guide

Designed by José Ricci. Rotterdam, The Netherlands, December 26, 2026.
Code written with Claude.

This is a short guide. The complete manual, `A2Basic-1.4-Manual.pdf`, comes with
the disk images. OA is the Open Apple key (Command on a IIgs).

## Installation

Choose the disk image that suits your machine. They are in ProDOS block order.

| Image | When to use it |
|---|---|
| `A2Basic-DeskTop-32MB.hdv` | Emulators, and devices that work as a hard disk |
| `A2Basic-DeskTop-800K.po` | 3.5-inch drives, with Apple II DeskTop |
| `A2Basic-800K.po` | 3.5-inch drives, to start straight in A2Basic |
| `A2Basic-140K-1-Editor.po`, `A2Basic-140K-2-Compiler.po` | 5.25-inch drives. Start from disk 1 |

- **Emulator:** choose an Apple IIe with 128K or an Apple IIgs, attach the image and start from it.
- **Real computer:** copy the image to a device that reads disk images, or write it to a disk with a tool such as ADTPro.
- **A hard disk you already have:** copy the file A2BASIC.SYSTEM and the folder A2BASIC to the same folder.

Keep your programs on another disk, and do not write-protect the disk with
A2Basic: your open programs wait on it while a program runs.

A2Basic uses the memory of the /RAM disk. It warns you before it starts if /RAM holds files.

## First steps

1. On the start screen, choose Open a Program (OA-O). Open the folder SAMPLES and then GUESS.
2. Press OA-R to run it. The screen changes to Applesoft and the game starts.
3. At the end, press Return. You are in the editor again, where you left off.

## Keys

Menus open with Escape and the arrows, or with the mouse. OA-? shows the keys of the editor.

| Key | What it does | Key | What it does |
|---|---|---|---|
| OA-N, OA-O, OA-S | New, open, save | OA-R | Run |
| OA-X, OA-C, OA-V | Cut, copy, paste | OA-T | Check |
| OA-K, OA-A | Select, select all | OA-B | Compile |
| OA-Z | Undo, and again to redo | OA-Y | Auto Number |
| OA-F, OA-G, OA-H | Find, find next, replace | OA-D | Start screen |
| OA-L | Go to a line number | OA-P | Print |

## Writing

- With Auto Number, Return starts the next line with its number.
- Program > Renumber gives new numbers to all lines, and changes them in GOTO, GOSUB and THEN too.
- A line without a number gets one when you save, run or compile. An empty line is not kept.
- A2Basic opens and saves normal Applesoft files (BAS). It also opens text files (TXT) with a program, and Program > Export as Text writes one.

## Running

When a program ends, press Return to go back to the editor, or Escape to stay in
Applesoft (`&` comes back). After an error, the cursor is on the line where it
happened. Control-C stops a program. If it hangs, press Control-Reset. If you
have to switch the computer off, A2Basic opens your programs again the next time.

## Compiling

Program > Compile (OA-B) turns the program into 6502 machine language. Choose what to make:

| Choice | File | How to start it |
|---|---|---|
| System file | SYS, `NAME.SYSTEM` | From DeskTop or any program selector, without BASIC.SYSTEM |
| Binary executable | BIN | `BRUN NAME`, or `BLOAD` it and `CALL` its address. See the samples PRIMES and PRIMES.MAIN |

The name of a binary executable is yours to choose: nothing is added to it.

Whole numbers from -32768 to 32767 gain the most, about 5 to 34 times. Numbers
with decimals gain 2 to 3 times, and SIN, COS and LOG little. NEW, LIST, DEL,
LOAD, SAVE and CONT cannot be compiled.

## How long can a program be?

| To | The program can have |
|---|---|
| Edit it | About 20K of text with 128K; with extra memory, hundreds of K |
| Run it in Applesoft | About 35,000 bytes, as a BAS file |
| Compile it to a system file | A result of about 41K, with its simple variables |

When the compiled program does not fit, A2Basic compiles again by itself and
leaves some statements in Applesoft. It works the same, but is slower.
