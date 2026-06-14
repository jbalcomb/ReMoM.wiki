
MAGIC.EXE  
Search: "magic.exe"  
MGC  3158:0248  `__EXENAME__` db 'magic.exe',0,0,0  
MGC  3158:0254  `__EXEDATE__` FILE_DATE <3, 3, 1995>  
Search: "wizards.exe"  
MGC  31D1:303E  `cnst_EXESwap_File` db 'WIZARDS.EXE'  
Data-Segment Signature
MGC  31D1:0000  00 00 00 00 42 6F 72 6C 61 6E 64 20 43 2B 2B 20 2D 20 43 6F 70 79 72 69 67 68 74 20 31 39 39 31 20 42 6F 72 6C 61 6E 64 20 49 6E 74 6C 2E 00  ; 0,0,0,0,'Borland C++ - Copyright 1991 Borland Intl.',0  

WIZARDS.EXE  
WZD  3383:0580  `__EXENAME__` db 'wizards.exe',0
WZD  3383:058C  `__EXEDATE__` FILE_DATE <3, 3, 1995>  
Data-Segment Signature
WZD  36AA:0000  00 00 00 00 42 6F 72 6C 61 6E 64 20 43 2B 2B 20 2D 20 43 6F 70 79 72 69 67 68 74 20 31 39 39 31 20 42 6F 72 6C 61 6E 64 20 49 6E 74 6C 2E 00  ; 0,0,0,0,'Borland C++ - Copyright 1991 Borland Intl.',0  

---

random_seed  
MGC dseg:431E  
WZD dseg:7846  
uint32_t random_seed      = 0x35683568;  /* 896021864d  00110101011010000011010101101000b */  

RNG_AI_Turn_Seed  
WZD dseg:5E92  
uint32_t RNG_AI_Turn_Seed = 0x00002A57;  /*     10839d  00000000000000000010101001010111b */  

_turn  
WZD dseg:BD90  
int16_t _turn;  

_units  
WZD dseg:BD92  
int16_t _units;  

int16_t _cities;  

dseg:87C2 00 00                                               _human_player_idx dw 0
dseg:87C4 00 00                                               _unit dw 0                              ; DATA XREF: Save_SAVE_GAM+1A7t ...
dseg:87C6 00 00                                               _turn dw 0                              ; DATA XREF: Save_SAVE_GAM+18Fo ...
dseg:87C8 00 00                                               _units dw 0                             ; DATA XREF: Save_SAVE_GAM+177o ...
dseg:87CA                                                     ; int cities
dseg:87CA 00 00                                               _cities dw 0                            ; DATA XREF: Save_SAVE_GAM+15Fo ...
dseg:87CC 00 00                                               _difficulty dw 0                        ; DATA XREF: Save_SAVE_GAM+147o ...
 00 00                                               _magic dw 0                             ; DATA XREF: Save_SAVE_GAM+12Fo ...
 00 00                                               _landsize dw 0                          ; DATA XREF: Save_SAVE_GAM+117o ...


int16_t _difficulty;  
MGC dseg:87CEint16_t _magic;  
MGC dseg:87D0
int16_t _landsize;  
MGC dseg:87D2
int16_t _num_players;  

WZD dseg:BD94 00 00                                           _cities dw 0  
WZD dseg:BD96 00 00                                           _difficulty dw 0  
WZD dseg:BD98 00 00                                           _magic dw 0  
WZD dseg:BD9A 00 00                                           _landsize dw 0  
WZD dseg:BD9C 00 00                                           _num_players dw 0  

WZD dseg:BD6E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00+config_mom s_CONFIG_MOM_18 <0>  
WZD dseg:BD9E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00+magic_set s_MAGIC_SET <0>  

_players  
MGC dseg:6900  
WZD dseg:9ECA  
struct s_WIZARD _players[NUM_PLAYERS];  

_UNITS
WZD dseg:9EC2 00 00 00 00                                     _UNITS dd 0  

_CITIES
36AA:9CBC 00 00 00 00                                     _CITIES dd 0                            ; DATA XREF: Save_SAVE_GAM+2B9r ...
struct s_CITY * _CITIES;

struct s_LAIR * _LAIRS;
36AA:9CC0 00 00 00 00                                     _LAIRS dd 0                             ; DATA XREF: Save_SAVE_GAM+287r ...

struct s_TOWER * _TOWERS;
36AA:9CC4 00 00 00 00                                     _TOWERS dd 0                            ; DATA XREF: Save_SAVE_GAM+26Er ...

struct s_FORTRESS * _FORTRESSES;
36AA:9CC8 00 00 00 00                                     _FORTRESSES dd 0                        ; DATA XREF: Save_SAVE_GAM+255r ...

struct s_NODE * _NODES;
36AA:9CCC 00 00 00 00                                     _NODES dd 0                             ; DATA XREF: Save_SAVE_GAM+23Cr ...

36AA:9CD0 00 00 00 00                                     _landmasses dd 0                        ; DATA XREF: Save_SAVE_GAM+223r ...
36AA:9CD4 00 00 00 00                                     UU_TBL_2 dd 0                           ; DATA XREF: Save_SAVE_GAM+20Ar ...
36AA:9CD8 00 00 00 00                                     UU_TBL_1 dd 0                           ; DATA XREF: Save_SAVE_GAM+1F1r ...
36AA:9CDC 00 00 00 00                                     _world_maps dd 0                        ; DATA XREF: Save_SAVE_GAM+1D8r ...

36AA:9D1C 00 00                                           World_Data_Extra dw 0                   ; DATA XREF: UU_WrldDatBuf_Reset+7r ...
36AA:9D1E 00 00                                           g_graphics_cache_seg dw 0               ; DATA XREF: zzzCity_Screen_Load_Pictures+4r ...
36AA:9D20 00 00                                           World_Data dw 0                         ; DATA XREF: Diplomacy_Screen_Load__WIP+1Ar ...

WarpNode_SeedSave
WZD dseg:7048  uint32_t WarpNode_SeedSave = 0x000F9F9B;  /* SPELLY — save/restore slot around warp-node animation Random() draws */
