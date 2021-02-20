Welcome to the STU-MoM_Rasm wiki!

Master of Magic, v1.31 - Reassembly of MAGIC.EXE - (STU - Simtex Universe)  

Borland C++ v.30  
Intel 386 Real-Mode  
x86 Assembly, 16-bit  
Large Memory Model

IDA Pro v5.5
IDA FLAIR/FLIRT  
IDA SDK  
DOSBox Debug 0.74-3  
Clion  

Compiler Options:  
NOT 'combine strings'?  
? Compile for Fast Code or Small Code ?  

---

###Work-Flow:  
Close IDA  
Run script to switch IDA configuration files for output options (e.g., no comments, XREFs, etc.)  
Run script to produce files from IDA - ASM, INC, MAP, LST  
Run script to copy IDA output files to DOSBox devel directory  
Run `rescan` in DOSBox  
Copy 'dseg' from LST to _dseglst.ASM  
copy target segment from ASM to _seg<>.ASM  
open _seg<>.ASM in NotePad++  
Comment out IDA artifacts  
?...?  
Add segment definition to MRM_SEG.INC  
Add MRM_A.INC  
Add EXTRN  
Add PUBLIC  
?...?  
Open MAKE1ASM.BAT in Notepad (Right-Click -> Edit)  
Add _seg<>.ASM to MAKE1ASM.BAT  
Run `rescan` in DOSBox  
Run `MAKE1ASM.BAT` in DOSbox  
Add _seg<>.ASM to MRM.RSP  
Run `MAKE_MRM.BAT` in DOSbox  
Run `MRM.EXE` in DOSBox  
...  
Run script to copy DOSBox devel files to GitHub repo directory  
Open GitBash for GitHub repo directory (Ctrl-Alt-D)  
...git status, git branch, git checkout, git add, git commit -m "<overview>" -m "<detail>" -m "<detail>, git push -u, git checkout develop, git merge, git push -u, git checkout main, git merge, git push -u, ...  
...  
Announce update in 'Master of Magic - Fans' Discord server  
?Announce update in 'Master of Magic' Realms-Beyond forum?  
?Announce update in 'MOO2' Discord server?  
