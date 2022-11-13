# MoX

Dasm -> Asm -> Casm -> C/C++  



## Memory Model Agnostic (MMA)
Segment Memory vs. Linear Memory  
eliminating code specific to Segment Addresses, Segment Pointers, and Far Pointers  
macros in ST_DEF.H / MoX_DEF.H  
overlaps with DOS specific code  

## ST -> MoX
Types  
Manifest Constants  
Macros  
Pointers  
EMM  

### Types
Segment Address  
Segment Pointer  
Far Pointer  
DB, DW, DD  

### Pointers
A Far Pointer can only address 64 KB of SRAM, from the memory segment in the segment portion of the far pointer.  

