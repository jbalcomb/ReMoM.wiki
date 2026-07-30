
g_mouse_x  
MGC  31D1:4394  
WZD  36AA:78C2  
int16_t g_mouse_x = 158;  
g_mouse_y  
MGC  31D1:4396  
WZD  36AA:78C4  
int16_t g_mouse_y = 100;  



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

_human_player_idx  
MGC dseg:87C2  
_unit  
MGC dseg:87C4  
_turn  
MGC dseg:87C6  
WZD dseg:BD90  
int16_t _turn;  

_units  
WZD dseg:BD92  
MGC dseg:87C8  
int16_t _units;  

_cities  
MGC dseg:87CA  
WZD dseg:BD94  
int16_t _cities;  

_difficulty  
MGC dseg:87CC  
WZD dseg:BD96  
int16_t _difficulty;  

MGC dseg:87CE  
WZD dseg:BD98  
int16_t _magic;  
MGC dseg:87D0  
WZD dseg:BD9A  
int16_t _landsize;  
MGC dseg:87D2  
WZD dseg:BD9C  
int16_t _num_players;  


WZD dseg:BD6E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00+config_mom s_CONFIG_MOM_18 <0>  
WZD dseg:BD9E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00+magic_set s_MAGIC_SET <0>  


_players  
MGC dseg:6900  
WZD dseg:9ECA  
struct s_WIZARD _players[NUM_PLAYERS];  

movepath_cost_map  
MGC 31D1:89BA  
WZD 36AA:9CA4  
struct s_MOVE_PATH * movepath_cost_map;  

movement_mode_cost_maps  
MGC 31D1:89C2  
WZD 36AA:9CAC  
struct s_MOVE_MODE_COST_MAPS * movement_mode_cost_maps;  

_square_explored  
MGC 31D1:89C6  
WZD 36AA:9CB0  
uint8_t * _square_explored;  

_map_square_flags  
MGC 31D1:89CA  
WZD 36AA:9CB4  
uint8_t * _map_square_flags;  

_map_square_terrain_specials  
MGC 31D1:89CE  
WZD 36AA:9CB8  
uint8_t * _map_square_terrain_specials;  

_CITIES  
MGC 31D1:89D2  
WZD 36AA:9CBC  
struct s_CITY * _CITIES;  

_LAIRS  
MGC 31D1:89D6  
WZD 36AA:9CC0  
struct s_LAIR * _LAIRS;  

_TOWERS  
MGC 31D1:89DA  
WZD 36AA:9CC4  
struct s_TOWER * _TOWERS;  

_FORTRESSES  
MGC 31D1:89DE  
WZD 36AA:9CC8  
struct s_FORTRESS * _FORTRESSES;  

_NODES  
MGC 31D1:89E2  
WZD 36AA:9CCC  
struct s_NODE * _NODES;  

_landmasses  
MGC 31D1:89E6  
WZD 36AA:9CD0  
uint8_t * _landmasses;  

UU_TBL_2  
MGC 31D1:89EA  
WZD 36AA:9CD4  
int8_t *  connectivity_grid_sea;  

UU_TBL_1  
MGC 31D1:89EE  
WZD 36AA:9CD8  
int8_t *  connectivity_grid_land;  

_world_maps  
MGC 31D1:89F2  
WZD 36AA:9CDC  
uint8_t * _world_maps;  
int16_t (*p_world_map)[WORLD_HEIGHT][WORLD_WIDTH];  

36AA:9D1C 00 00                                           World_Data_Extra dw 0                   ; DATA XREF: UU_WrldDatBuf_Reset+7r ...  
36AA:9D1E 00 00                                           g_graphics_cache_seg dw 0               ; DATA XREF: zzzCity_Screen_Load_Pictures+4r ...  
36AA:9D20 00 00                                           World_Data dw 0                         ; DATA XREF: Diplomacy_Screen_Load__WIP+1Ar ...  

_UNITS  
MGC 31D1:68F8  
WZD 36AA:9EC2  
struct s_UNIT * _UNITS;  

WarpNode_SeedSave  
WZD dseg:7048  uint32_t WarpNode_SeedSave = 0x000F9F9B;  /* SPELLY — save/restore slot around warp-node animation Random() draws */  

_ai_continents  
WZD 36AA:8890  
struct s_AI_CONTINENTS _ai_continents;  

_ITEMS  
MGC 31D1:64B0  
WZD dseg:9136  
struct s_ITEM * _ITEMS;  

_HEROES2  
MGC 31D1:65AC  
WZD dseg:9232  
struct s_HEROES * _HEROES2[NUM_PLAYERS];  

_ai_landmass_dock_squares_heads  
WZD 36AA:9D2A  
int16_t * _ai_landmass_dock_squares_heads[NUM_PLANES];  
_ai_landmass_dock_squares_lists  
WZD 36AA:9D32  
int16_t * _ai_landmass_dock_squares_lists[NUM_PLANES];  
_ai_landmass_dock_squares_wy_array  
WZD 36AA:9D3A  
int8_t * _ai_landmass_dock_squares_wy_array[NUM_PLANES];  
_ai_landmass_dock_squares_wx_array  
WZD 36AA:9D42  
int8_t * _ai_landmass_dock_squares_wx_array[NUM_PLANES];  
_ai_own_stack_count  
WZD 36AA:9D4A  
int16_t _ai_own_stack_count;  
_ai_own_stack_unit_list  
WZD 36AA:9D4C  
int16_t * _ai_own_stack_unit_list[MAX_AI_STACKS];  
_ai_own_stack_unit_count  
WZD 36AA:9E8C  
SAMB_ptr _ai_own_stack_unit_count;  
_ai_own_stack_type  
WZD 36AA:9E90  
SAMB_ptr _ai_own_stack_type;  
_ai_own_stack_wp  
WZD 36AA:9E94  
SAMB_ptr _ai_own_stack_wp;  
_ai_own_stack_wy  
WZD 36AA:9E98  
SAMB_ptr _ai_own_stack_wy;  
_ai_own_stack_wx  
WZD 36AA:9E9C  
SAMB_ptr _ai_own_stack_wx;  
_ai_landmass_land_squares_heads  
WZD 36AA:9EA0  
int16_t * _ai_landmass_land_squares_heads[NUM_PLANES];  
_ai_landmass_land_squares_lists  
WZD 36AA:9EA8  
int16_t * _ai_landmass_land_squares_lists[NUM_PLANES];  
_ai_landmass_land_squares_wy_array  
WZD 36AA:9EB0  
int8_t * _ai_landmass_land_squares_wy_array[NUM_PLANES];  
_ai_landmass_land_squares_wx_array  
WZD 36AA:9EB8  
int8_t * _ai_landmass_land_squares_wx_array[NUM_PLANES];  

hero_names_table  
MGC 31D1:68FC  
WZD dseg:9EC6  
struct s_INACTV_HERO * hero_names_table;  
