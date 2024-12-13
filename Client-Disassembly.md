Getting reverse engineering tools (Ghidra, IDA) to work on the client presents a particular difficulty.  The executable is a Win16 application, but really is a short loader ([OpenWatcom's 32-bit DPMI init](https://github.com/open-watcom/owp4v1copy/blob/master/bld/win386/c/wininit.c)) around the 32-bit "actual" engine code.  Basically, the stub will set up Protected Mode with a single flat memory segment for running the real code, and then offer a way to switch back to the stub whenever it needs to use a non-PM windows API.

The win16 EXE loader will ask for n segments, which all have numbers. after loading the EXE into those segments, the loader will go through the relocation table (which contains offsets and stuff for every time a segment is referenced in code) and hotpatch all of the code to point at the segment IDs windows handed out.

RE tools will only disassemble the 16-bit code, as they're unaware of the 32-bit loader function, and so a majority of the executable is not analyzed.  One way to crack this is to extract the 32-bit block from the executable, then load the .bin as bare x86 instructions to Ghidra.  A tool to do this is provided in the repository as [unwatcom.pl](https://github.com/greg-kennedy/DarkSunOnline/blob/main/unwatcom.pl) - usage is `unwatcom.pl mdark.exe mdark.bin` which produces an output file usable in Ghidra.

[Mr. Crowbar histogram](https://github.com/moralrecordings/mrcrowbar) of `MDARK.EXE`. Gray areas are plaintext blocks, the brightly colored are likely machine code.  There's only 22kb of win16 code.  The rest is 1.7mb of 32-bit code, and the remainder is debug information (see below).
![mrchist](https://github.com/user-attachments/assets/dbc499fc-15e9-4595-9e69-4cc71e615068)

# Debug Information
Version 1.0 of `MDARK.EXE`, built with a version of Watcom C++, includes debug information!  Using OpenWatcom 1.9 with `wdump.exe` we can get EXE information but also the debug symbols in a usable pattern.

* [Output of wdump.exe -a mdark.exe: executable info](https://github.com/user-attachments/files/16988248/mdark-a.txt)
* [Output of wdump.exe -d mdark.exe: debug info](https://github.com/user-attachments/files/16988249/mdark-d.txt)

The `mdark-d.txt` file can be converted to a Ghidra `.sym` file and used to add the symbols to the disassembly.  A tool to do this is available in the repository as well as [dump2sym.pl](https://github.com/greg-kennedy/DarkSunOnline/blob/main/dump2sym.pl)