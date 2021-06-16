= Simple 6502 in JS

Things about 6502
- wiki 6502-tricks
- Ref/ : has a number of 6502 interpreters, like few Forths, some 6502 ref stuff.
- jasm.js : a programmable assembler that does codegenerating using javascript.
- gen.pl : generates simple6502.js (actually it's old, generate fil.js and use it)
- ALF - ALphabetical Forth : what if we replaced SWEET16 with a "forthy" readable forth one letter (or symbol) mnemonics?
- F8rth.js : Envy of simplicity of implementing 16 bit Forths on 16 bit machines, this is a "pure" 8 bit Forth. ByteForth? The cell-size is 8-bit! It can only address 256 bytes. TOS (datastack) is kept in A, push/pop is used for it. The return stack is in the same page! So be careful with mixing JSR with stack manipulations...
When starting, it interprets from "address 0" till first 0-byte, results are shown "inline", CTRL-R reruns the code. You can edit the code (add chars, DEL/BS), nothing shown after "point". If you're program is too big it'll run into the stacks!