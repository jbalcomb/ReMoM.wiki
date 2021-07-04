# Work-Flow - Rasm_MoM131

## Disassembly (Dasm)
IDA .cfg
Produce File -> ASM, INC, Map, List
Close IDA  
Run script to switch IDA configuration files for output options (e.g., no comments, XREFs, etc.)  
Run script to produce files from IDA - ASM, INC, MAP, LST  
Run script to copy IDA output files to DOSBox devel directory  

## Reassembly (Rasm)
Run `rescan` in DOSBox  
Copy 'dseg' from LST to _dseglst.ASM  
copy target segment from ASM to _seg<>.ASM  
open _seg<>.ASM in NotePad++  
Comment out IDA artifacts  

## C/C++ & Assembly (Casm)
Add segment definition to MRM_SEG.INC  
Add MRM_A.INC  
Add EXTRN  
Add PUBLIC  

## Configure & Build
Open MAKE1ASM.BAT in Notepad (Right-Click -> Edit)  
Add _seg<>.ASM to MAKE1ASM.BAT  
Run `rescan` in DOSBox  
Run `MAKE1ASM.BAT` in DOSbox  
Add _seg<>.ASM to MRM.RSP  
Run `MAKE_MRM.BAT` in DOSbox  
Run `MRM.EXE` in DOSBox  

## Publish
Run script to copy DOSBox devel files to GitHub repo directory  
Open GitBash for GitHub repo directory (Ctrl-Alt-D)  
...git status, git branch, git checkout, git add, git commit -m "<overview>" -m "<detail>" -m "<detail>, git push -u, git checkout develop, git merge, git push -u, git checkout main, git merge, git push -u, ...  

## Announce
Announce update in 'Master of Magic - Fans' Discord server  
?Announce update in 'Master of Magic' Realms-Beyond forum?  
?Announce update in 'MOO2' Discord server?  


***

***

***

HMS-PinkThad2  
RPi-Devel  
Night_Rider  
VBVM Win98SE_Dev (BCpp30, BCpp5, Delphi7)  
VBVM Win95B21c (UltraEdit)  
HVVM OpenWatcom2  
J:\STU\WD\IDA55\  
J:\STU\WD\IDA55\icd\stu_learning.idc  
J:\STU\WD\IDA55\icd\stu_seg_info.idc  
J:\STU\WD\IDA55\icd\stu_proc_info.idc  
J:\STU-DASM\IDA55_MoM131\  
J:\STU\DBWD\devel\Rasm_MoM\  
J:\STU-DASM\IDA55_MoM131\ => J:\STU\DBWD\devel\Rasm_MoM\_Dasm_Mom\IDA55_MoM131\  
J:\STU-DASM\IDA55_MoM131\__MAGIC.asm => J:\STU\DBWD\devel\Rasm_MoM\_Dasm_Mom\IDA55_MoM131\__MAGIC.asm  
J:\STU-DASM\IDA55_MoM131\__MAGIC.inc => J:\STU\DBWD\devel\Rasm_MoM\_Dasm_Mom\IDA55_MoM131\__MAGIC.inc  
E:\000000\Programs\DOSBox-0.74-3\DOSBox.exe -userconf  
C:\Users\jbalcomb\AppData\Local\DOSBox\dosbox-0.74-3.conf  
? Notepad++, Visual Studio Code TASM/MASM, OpenWatcom2, UltraEdit32, BCpp3, BCpp5, MASM32, VisualMASM, NASM, CLion, ??? ?  
