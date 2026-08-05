# Experiments with the Altirra emulator using basic, assembly, and machine learning

## Atari 400/800 Basic Examples

~~~basic
NEW
ENTER "H6:FILENAME.BAS"
RUN
~~~

- Filenames need to be 8 alphanumeric characters (and underscores) or less.
- NEW: erases current program in memory.
- ENTER: loads the program into RAM.
- H6: the virtual drive mapped to the host file location.
- RUN: executes the program.
- Pause/Break key: halts the program if necessary.

## Assembly

[Atasm Altirra Bridge](https://marketplace.visualstudio.com/items?itemName=cerebus.atasm-altirra-bridge)

- In VSCode settings (search atasm):
  - Change Atasm Path to actual path. Enclose in quotes if there are spaces in the path.
  - Change Emulator Path to path of Altirra64.exe. No need for quotes.
  