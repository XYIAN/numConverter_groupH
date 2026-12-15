# numConverter (Group H)

> **Status: frozen, not maintained.** A fall 2020 class project preserved as submitted. The code is kept as it was handed in; no fixes or updates are planned.

A number base converter written in MIPS assembly, with a C++ prototype. You enter a number and its base (2, 8, 10 or 16), then choose an output base and the program converts it, including floating-point and negative input, and offers to convert again. The source headers call it the "CST237 - Class Project - Number/Base Converter", by **Group H**; the repo history runs from 2020-11-17 to 2020-12-15 (the assembly header is dated 3 December 2020).

## Team

Credited as shown in the repository:

- Kyle Dilbeck ([XYIAN](https://github.com/XYIAN))
- Isaac Hirzel ([isaac-hirzel](https://github.com/isaac-hirzel), commits appear as "Ike Hirzel"/"ikehirzel"). The history shows the C++ conversion work and much of the assembly implementation.
- [ttury](https://github.com/ttury), listed by GitHub as a contributor
- The source headers also name Jennifer S Lopez and Nicole Weber as group members (spelled "Nicole Webber" in `final.asm`)

## Repository contents

| File | What it is |
|---|---|
| [`final.asm`](final.asm) | Final MIPS assembly submission (MARS) |
| [`number_converter.asm`](number_converter.asm), [`mipsRestart.asm`](mipsRestart.asm) | Earlier / alternate MIPS versions |
| [`main.cpp`](main.cpp) | C++ prototype of the converter used to design the assembly |
| [`BlockDiagram2.pdf`](BlockDiagram2.pdf), [`Resources/BlockDiagram2.drawio`](Resources/BlockDiagram2.drawio) | Block diagram (PDF and draw.io source; open the `.drawio` at [app.diagrams.net](https://app.diagrams.net/)) |

## How to run

- **Assembly:** open `final.asm` in the [MARS MIPS simulator](https://dpetersanderson.github.io/) (a Java program; `mars.jar` is not included in this repo) and assemble and run it. From a shell, `java -jar mars.jar final.asm` should also work. It prompts for the number and bases.
- **C++ prototype:** `g++ -o main main.cpp && ./main` (compiles with a warning on a current toolchain; not re-tested beyond a compile).

## Notes

- The code is preserved as submitted.
- The original README was a submission checklist linking to a GitHub Projects board and to Google Drive documents (design document, prototype, final presentation, final report). The Projects board has been retired by GitHub and the Google documents are no longer available, so those links were removed.
