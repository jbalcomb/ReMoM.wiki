# IDA Pro 5.5 Settings


NOTE: putting "USE_TABULATION = NO" in idauser.cfg does not appear to work  
NOTE: even putting this in the ida.cfg does not appear to work  
NOTE: I did confirm that IDA is saving some configuration changes, across reloads, restarts, and reboots, but I have yet to figure out where.  
My best guess at this point is that some of them are in the IDB and supporting files, some of them are in the registry, and some of them are in the three .cfg files.  


NOTE: The 'ida.cfg' makes reference to overriding settings in the Windows Registry.
The registry keys are 'Computer\HKEY_CURRENT_USER\Software\Hex-Rays\' and 'HKEY_USERS\S-...\Software\Hex-Rays\'.
There are a few conflicting settings under IDA->Desktop->Default->Database Windows and IDA->Desktop->GoodStart->Database Windows.
It seems, whatever the circumstance, when IDA crashes or baulks on an IDB it automatically resets to these.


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

