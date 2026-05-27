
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

int16_t _difficulty;  
int16_t _magic;  
int16_t _landsize;  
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

WZD dseg:9EC2 00 00 00 00                                     _UNITS dd 0  

WarpNode_SeedSave
WZD dseg:7048  uint32_t WarpNode_SeedSave = 0x000F9F9B;  /* SPELLY — save/restore slot around warp-node animation Random() draws */
