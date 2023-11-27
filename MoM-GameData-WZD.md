


WIZARDS.EXE
MoMv131



Offsets
...from Beginning of File (BOF)
...from beginning of Code Segment (CSEG) (CS)
...from beginning of Data Segment (DSEG) (DS)



RT      Race Table
UTN	    Unit Type Name
UTT	    Unit Type Table



WZD_OFS

WZD_OFS_DSEG
0x294A0

WZD_OFS_UTN
0x2B673

WZD_DSEG_OFS_UTN
0x294A0 + 0x21D3







## Access Data

load WZD  
ptr to data-set  
...  
whole file as array  
whole file as structure  
...  

_UNITS[]  
    s_UNIT ==> s_UNIT_TYPE  
_unit_type_table  
    s_UNIT_TYPE ==> s_UNIT_PROTOTYPE  
_unit_race_table  
    s_RACE  



Meh.
198 Unit Types, with 120 Names






Unit Type Table

198 records of 36 bytes

includes relative offset in Data Segment to the Unit Type Name

Unit Type Name
120 records, of varying length, of c-strings / character arrays



Hrrrmm...
array of 20
element is pointer to character array, offset in DSEG
but, also, maybe, pointer is to race struct
whose first member is pointer to chracter array
so, 20 pointers to someting...


dseg:1D86
D9 21
_unit_race_table dw 21D9h
; DATA XREF: IDK_CityScrn_Draw+FBr ...

 D9 21 03 00 14 00 0A 00 19 00 00 00 00 00 00 00+_unit_race_table  = s_RACE ptr $        ; DATA XREF: IDK_CityScrn_Draw+FBr ...
dseg:1D86
2B226
38826
...
...
...
dseg:1ED6
2B376
38976

2B376 - 2B226 = 150  336  / 24 = 14





14 races?

'ArmyList Screen' and 'Unit Statistics Popup'
if race >= 15
¿ array of 21 ?

dseg:1EBA 00 00 00 00 D8 26 04 00 0B 00 11 00 22 00 0D 00+IDK_race_name_GTE_16 dw offset NullPtr_Logic_Var
dseg:1EBA
2B35A
3895A
...
{ offset cnst_Rlm5_Arcane, offset cnst_Rlm0_Nature, offset cnst_Rlm1_Sorcery, offset cnst_Rlm2_Chaos, offset cnst_Rlm3_Life, offset cnst_Rlm4_Death }
{ Rlm5_Arcane, Rlm0_Nature, Rlm1_Sorcery, Rlm2_Chaos, Rlm3_Life, Rlm4_Death }
{ Arcane, Nature, Sorcery, Chaos, Life, Death }
...
dseg:1EE4
2B384
38984

dseg:1ED6 89 20                                           dw 2089h
dseg:1ED8 DE 26                                           dw 26DEh
dseg:1EDA E5 26                                           dw 26E5h                                ; DATA XREF: EZ_TreasureDialog+28Cr
dseg:1EDC EC 26                                           dw 26ECh
dseg:1EDE F4 26                                           dw 26F4h
dseg:1EE0 9C 21                                           dw 219Ch
dseg:1EE2 FA 26                                           dw 26FAh

