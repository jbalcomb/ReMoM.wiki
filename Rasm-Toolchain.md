# Rasm Tool-Chain

DOSBox 0.73  

Borland C++ 3.0  
BCC  
TASM  
TLINK  

.RSP - response file:  
Borland_C++_Version_3.1_Tools_and_Utilities_1992.pdf  
Chapter 4 TLINK: The Turbo Linker  
Page 56 (PDF Page 65)  

TLINK.CFG  
Borland_C++_Version_3.1_Tools_and_Utilities_1992.pdf  
Chapter 4 TLINK: The Turbo Linker  
Page 57 (PDF Page 66)  


BCC -ll -lm -ls -lv -ml -v -y @MRM.RSP  
? MAKEFILE ?
? MAKEFILE.MAK ?

---

There are some things I learned and then forgot.  
e.g.,  
There was/is a real good reason why I moved to using a RSP file.  
-It might be about BCC/TASM/TLINK defaults or about how many source files you can pass them on the command-line.  
There was/is a real good reason why I moved to using BCC, instead of TASM and TLINK.  
-This is likely because I am calling ASM from C. And, because I don't understand build and linking object files.  
