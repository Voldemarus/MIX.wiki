## About
This repository is devoted to implement IDE for MIX computer assembler editor, assembler and debugger as a native application for Mac OS X.

MIX is a pseudocomputer proposed by D.Knuth in his famous Art Of Programming book as a generalized representation of CPU from the1970th years. Now the similar architecture is widely used in various microcontrollers, so MIX is not as outdated as it seems to be. At the same way I didn't found any implementation fo MIX for Mac. So I decided to develop my own MIX machine. 

Current state of development - CPU Core. Command matrix should be realized, to imitate all commands, represented in "machine codes" with internal data representation. 

To provide consistency with MIX core explained in book extensive unit testing is used.

## Extensions 

MIXCORE allows to use both 6-bit byte (as in Knuth' book) and 8-bit.

## Incompatibility

* Bytes 0 and 1 in memory words are interpreted separately. So commands like LDA MEMORY (1:1) are valid, unlike version in the book. 
* Knuth doesn't mention Program Counter as separate hardware register. Bu to work properly I introduced this register to the CPU model. When program counter exceeds size of memory (MIX_MEMORY_SIZE) it resets to 0 and continue without any exceptions generated.   
* When index regster is loaded with value of memory cell higher three bytes are just ignored. In original version
content of index register in this case is undefined.


 