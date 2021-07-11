# Rasm Asm C Cpp

x86 Assembly <-> C <-> C++  
x86 Assembly <-> C  
C <-> C++  
x86 Assembly <-> C++  

---

## x86 Assembly
? TASM Ideal vs. MASM ?
; Enables assembly of non-privileged (real mode) 386 processor instructions and 387 numeric coprocessor instructions.
P386N ; TASM
?.386 or .386C? ; MASM

; Sets the memory model for simplified segmentation directives.
MODEL LARGE ; TASM
.MODEL LARGE ; MASM

---

```pre
Borland Turbo Assembler Version 2.0 User's Guide (1990)
Chapter 5 The elements of an  assembler program
The format of a line
Page 81 (PDF Page 95)

Assembly language source code lines follow this format:

    <label> <instruction/directive> <operands> <;comment>

where
  <label> is an optional symbolic name;
  <instruction/directive> is either the mnemonic for an instruction or a directive;
  <operands> contains a combination of zero, one, or two (or sometimes more)
    constants, memory references, register references, and text strings,
    as required by the particular instruction or directive;
  <;comment> is an optional comment.
```
```pre
Borland Turbo Assembler Version 2.0 User's Guide (1990)
Chapter 5 The elements of an  assembler program
The format of a line
Page 82 (PDF Page 96)

Labels can consist of the following characters:
    A-Z    a-z    _    @    $    ?   0-9

A period (.) is also allowed in MASM mode, as the first character only.
The digits 0-9 cannot be used as the first character of a label.
A single $ or ? has a special meaning, so neither can be used as a user symbol name.

...

Both labels that appear on lines without directives or instruction mnemonics
 and labels that appear on lines with instructions
 must end with a colon.
```
```pre
Borland Turbo Assembler Version 2.0 User's Guide (1990)
Chapter 5 The elements of an  assembler program
Expressions
Page 92 (PDF Page 106)
Here are the operators that can be used in expressions:
    <>, (), [], LENGTH, MASK, SIZE, WIDTH
    .(structure member selector)
    HIGH, LOW
    +, - (unary)
    : (segment override)
    OFFSET, PTR, SEG, THIS, TYPE
    *, /, MOD, SHL, SHR
    +, - (binary)
    EQ, GE, GT, LE, LT, NE
    NOT
    AND
    OR, XOR
    LARGE, SHORT, SMALL, .TYPE
```
```pre
@data is the .DATA 'DATA' SEGMENT
...which is the *default*, by way of 'Simple ? Directives'
All other data segments must use the 'Standard ? Directives'
NOTE: As yet, I do not know how to manually create the .DATA segment.
```
```pre
Segment Override Prefix  (TA2UG, Ch9)
`MOV AL,[BX]` is implicitly `MOV AL,DS:[BX]`
When using ES, the segment override prefix is required.
NOTE:
     The ASSUME directive can result in Turbo Assembler inserting a segment override prefix,
       by automatically determining that a named memory reference is not accessible relative to DS.
```
```pre
ALWAYS use DOSSEG (on the first line, in all programs)
```
```pre
 An ASSUME CS: directive is required
 in every program that uses the standard segment directives,
 since Turbo Assembler needs to know about the code segment in order to set up an executable program.
ASSUME DS: and ASSUME ES: are usually used as well
 so that Turbo Assembler knows what memory locations you can address at any given time.
NOTE:
     "...is required..." Required *where*?!?
     Looks like in `SEGMENT 'CODE'`, unless (and/or?) it is in `DGROUP GROUP`
```
```pre
AND lets you isolate a specific bit, or force specific bits to 0.

OR lets you force a specific bit(s) to 1.

[XOR] lets you flip the value of selected bits within a byte.
  By the way, XOR is a handy way to zero a register.

NOT simply flips each bit in the operand to the opposite state,
  just as if an XOR with a source operand of 0FFh had been executed.
```
```pre
PROC and RET implicitly include NEAR or FAR, depending on the memory model selected with the .MODEL directive.
PROC NEAR and RETN explicitly define that IP is pushed on to the Stack, for a CALL or Jump
PROC FAR and RETF explicitly define that CS and IP are pushed on to the Stack, for a CALL or Jump.
Therefore, the *best* default is to ALWAYS specify PROC FAR and RETF.
```
```pre
SearchTerm: STRUC, struct, structure, structures
all the following lines do exactly the same thing:
    mov ax, [bx.AGE]               : <- IDA55's style
    mov ax, [bx].AGE
    mov ax, [bx+AGE]
    mov ax, [bx]+AGE
```
