# mmlc (MML Compiler)
mmlc is an MML compiler dedicated to SuperC.
Since there is a separate page for MML commands, we will only explain how to use the program here.

## Usage
Basically, just type **mmlc `MML file name` `output SPC file name`** on the command line.

## Options
There's not much to explain, but here we go.

Type `mmlc -?` to get a list of options.

### -c
Generate data for SNES ROM.
The output data is not an SPC file, but only song data including tone definitions.

### -d
Print debug information.
Since all the data to be compiled is output one by one, the amount of text printed can be quite staggering.

It is recommended to use this only in cases of compiling bugs and suspicious situations.

Do not use unless *completely necesary*!
### -v
Print version info for mmlc.

### -?
Print mmlc usage and command line options.
