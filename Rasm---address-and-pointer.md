
segment, offset, segment:offset  
segment pointer, near pointer, far pointer  
DS:SI, ES:DI  
16-bit value, 32-bit value  

type and size  


assembly has size but not type (DB, DW, DD; 8,16,32-bit)  
only uses 16-bit values for segment and offset  
e.g., DOS Allocate Memory returns a "segment address" in AX - AX:0000  
MSC600: unsigned _cdecl _dos_allocmem( unsigned       , unsigned *            );  
BCpp30: unsigned _Cdecl _dos_allocmem( unsigned __size, unsigned _FAR *__segp );  
MSC600 has "_segment", BCpp30 has "_seg". Not yet sure if they are equal/equivalent.  
MSC600 also has "_based" and "based heap functions". Not yet sure where these fit in or why BCpp30 has no such thing.  

..."segment address" ~= "DOS memory segment" ~= unsigned int ~= 16-bit ~= "segment pointer ~= (void _seg *) / (void _segment *) ~= FP_SEG()  

```c
typedef void _seg * memptr;
void MM_GetPtr (memptr *baseptr,unsigned long size);
```
```c
/* MSC600 - DOS.H */
/* macros to break C "far" pointers into their segment and offset components
 */
#define FP_SEG(fp) (*((unsigned _far *)&(fp)+1))
#define FP_OFF(fp) (*((unsigned _far *)&(fp)))
/* MSC600 - MALLOC.H */
/* constants for based heap routines */
#define _NULLSEG	((_segment)0)
#define _NULLOFF	((void _based(void) *)0xffff)

```

C /needs/ to know to use the /memory address/ as a pointer and what /type/ is being pointed to  
MSC600: void _far * _FAR_ _cdecl  _fmalloc( size_t );  
BCpp30: void  far *       _Cdecl farmalloc( unsigned long __nbytes );  

---

In MoM, there are regular occurrences of a call to `Allocate_Space()` followed immediately by calls to `MK_FP0()`.  
So, we know for certain that `Allocate_Space()` returns a segment address/pointer, which it /extracts/ from the Far Pointer returned from `farmalloc()`.  
This seems likely to be a progression from the use of `DOS_Allocate_Space()` - using DOS Int 21h, 48h - which returns a "segment address".  
The use of 'paragraphs' and conversion to and from would also seem to support this conclusion.  


...in the 'LBX Load' functions...  
...'g_LBX_Header' is assigned the return value from `Allocate_Space()`...  
...passed to `lbx_read_sgmt()`...  

