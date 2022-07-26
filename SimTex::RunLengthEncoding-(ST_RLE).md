SimTex - Run-Length Encoding (ST_RLE)  
FLIC, FLI, FLC, FLIClib, Animator, Animator Pro  
Column-Wise  
Read from SRAM or EMM, Write to VRAM  
Four Functions - w/wo EMM, w/wo Alternate Colors  
Similar to (based on?), but different from RLE used by FLI Lib / Autodesk Animator  

***
~= FLI Column/Line(!ScanLine) Encoding *Type*: {0xFF,0x80,0x00} {skip,decode,copy}
***

LODSB  
if (AL = 0xFF) { GOTO @@SkipColumn }  
MOV DH, AL  
LODSB  
MOV DL, AL  
CMP DH, 0  
JS @@ULC_Run_Count  
// JS - Jump Signed - Jump If Sign Flag is Set (SF=1)  
// `CMP DH, 0` is functionally equivalent to `TEST DH, DH`  
// if (DH & 0x80) { ... }  
// .:. if negative, do LC or BRUN; if non-negative, do COPY  (? like FLIC Lib Chunk Type - LC, BRUN, COPY ?)  




