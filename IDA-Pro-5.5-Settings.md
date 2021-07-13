# IDA Pro 5.5 Settings


NOTE: putting "USE_TABULATION = NO" in idauser.cfg does not appear to work  

NOTE: The 'ida.cfg' makes reference to overriding settings in the Windows Registry, but I do not see any of these settings in there.
The registry keys are 'Computer\HKEY_CURRENT_USER\Software\Hex-Rays\' and 'HKEY_USERS\S-...\Software\Hex-Rays\'.

Settings to make output ASM easier to reformat for reassembly  
Short-list of those that are different from working on the disassembly in IDA   

Display  
Stack Pointer [off]  
Opcode byte [off]  
Comments [off]  
Xrefs [zero/off]  
Spaces for tabulation [four]  

Target assembler: Borland TASM in Ideal mode  

Manually Unhide All  
Structures  
Enumerations  
Functions  
NOTE: Search for "PRESS KEYPAD "+" TO EXPAND" in the ASM output to check that this was done correctly  
..."COLLAPSED STRUCT"...  
..."COLLAPSED ENUM"...  
..."COLLAPSED FUNCTION"...  

