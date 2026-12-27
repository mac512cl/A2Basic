# A2Basic

A development environment for Applesoft BASIC that runs on the Apple II itself: write, run and compile programs with windows, menus and a mouse, in the graphical style of the Apple II DeskTop. For the Apple IIe with 128K, the IIc and the IIgs.

![The editor with the sample SIEVE](docs/editor.png)

Designed by José Ricci, Rotterdam, The Netherlands. Code written with Claude.

## Download

Every version is on the [Releases](../../releases) page, with what changed in it. Get the [latest one](../../releases/latest):

- `A2Basic-X.Y-disks.zip`: the disk images, the guide and the manual.
- `A2Basic-X.Y-Manual.pdf`: how to install and use A2Basic.

## What it does

- **Editor** for normal Applesoft files (BAS) and text files: commands and functions in bold, automatic line numbers, renumbering, find and replace, undo, clipboard, printing, and up to 10 programs at once with extra memory.
- **Run** in the real Applesoft of the computer. After an error, the editor goes to the line.
- **Check** finds mistakes without running the program.
- **Compile** to 6502 machine language, on the Apple II. The sample SIEVE goes from 67 to 4 seconds. The result is a system file (`NAME.SYSTEM`) that starts from ProDOS, or a binary executable (`NAME.BIN`) for BRUN and CALL, for a fixed address or relocatable.
- **A2B programs**: Applesoft with DHGR, DHGR5, RECT, CIRCLE, BOX and FILL, to draw in high and double high resolution. They have their own file type, and run and compile like the others. See the sample SHAPES.
- **Long programs**: the editor uses all the memory that there is, and the compiler makes the result smaller when it would not fit.

![Pictures of the sample SHAPES in double high resolution](docs/shapes.png)

| Start screen | Compile | After an error |
| --- | --- | --- |
| ![Start screen](docs/start-screen.png) | ![Compile](docs/compile.png) | ![After an error](docs/error.png) |

## What you need

- An Apple IIe with 128K (extended 80-column card and double hi-res), an Apple IIc or an Apple IIgs.
- An 800K drive, a hard disk, or a card that holds disk images. The 140K disks work with one 5.25-inch drive.
- A mouse is optional.

A2Basic finds and uses RamWorks-compatible memory cards in the IIe and IIc, and the extra memory of the IIgs. With 128K one program can be open at a time; with extra memory, up to 10.

| Disk image | Contents |
| --- | --- |
| `A2Basic-DeskTop-32MB.hdv` | Hard disk with Apple II DeskTop, A2Basic and sample programs |
| `A2Basic-DeskTop-800K.po` | Apple II DeskTop, A2Basic and sample programs |
| `A2Basic-800K.po` | Starts A2Basic directly, with sample programs |
| `A2Basic-140K-1-Editor.po` | Start screen and editor |
| `A2Basic-140K-2-Compiler.po` | Compiler and sample programs. With the 140K disks, A2B programs have to be compiled to run them |

## Status

A2Basic has been tested in emulators of the IIe (enhanced and not enhanced), of the IIe with RamWorks, and of the IIgs. It has not yet been tested on a real Apple II or on a IIc. Work on copies of your programs. Suggestions and error reports are welcome in [Issues](../../issues).

## More

- [GUIDE.md](GUIDE.md): short user guide.
- [CHANGELOG.md](CHANGELOG.md): what changed in every version.

## Terms of use

A2Basic is free for personal use. Commercial use is not allowed. See [LICENSE.txt](LICENSE.txt).

The disk images also contain software by others, which these terms do not cover:

- The graphical toolkit and, on the disks with DeskTop in their name, the DeskTop programs, from the [Apple II DeskTop](https://github.com/a2stuff/a2d) project.
- ProDOS 8, which is based on Apple's ProDOS, and Apple's BASIC.SYSTEM 1.7.

Apple and Applesoft are trademarks of their owners. A2Basic is not related to them.
