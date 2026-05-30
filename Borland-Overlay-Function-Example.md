45D6:0000                                                 ; =============== S U B R O U T I N E =======================================
45D6:0000                                                 ; OON XREF: Loaded_Game_Update()
45D6:0000                                                 ; refreshes static assets, initializes and draws the
45D6:0000                                                 ; main overland view, and selects the human player's
45D6:0000                                                 ; next idle stack if any, moving all others with
45D6:0000                                                 ; destinations set automatically while iterating
45D6:0000                                                 ; through
45D6:0000                                                 ; Attributes: bp-based frame
45D6:0000                                                 proc Init_Overland far                  ; CODE XREF: j_Init_OverlandJ
45D6:0000                                                 itr1 = si
45D6:0000 55                                                  push bp
45D6:0001 8B EC                                               mov bp, sp
45D6:0003 56                                                  push itr1
45D6:0003
45D6:0003
45D6:0004 90                                                  nop
45D6:0005 0E                                                  push cs
45D6:0006 E8 C9 01                                            call near ptr PreInit_Overland      ; OON XREF
45D6:0009
45D6:0009
45D6:0009 33 F6                                               xor itr1, itr1
45D6:000B EB 13                                               jmp short loc_45D80
45D6:000D                                                 ; ---------------------------------------------------------------------------
45D6:000D                                                 loc_45D6D:                              ; CODE XREF: Init_Overland+24j
45D6:000D 8B C6                                               mov ax, itr1
45D6:000F BA 72 00                                            mov dx, size s_CITY                 ; sizeof s_CITY
45D6:0012 F7 EA                                               imul dx
45D6:0014 C4 1E BC 9C                                         les bx, [_CITIES]
45D6:0018 03 D8                                               add bx, ax
45D6:001A 26 C6 47 1F 00                                      mov [es:bx+s_CITY.bldg_status], bs_Replaced ; {-1:NotBuilt,0:Replaced,1:Built,2:Removed}
45D6:001A
45D6:001A
45D6:001F 46                                                  inc itr1
45D6:0020                                                 loc_45D80:                              ; CODE XREF: Init_Overland+Bj
45D6:0020 3B 36 94 BD                                         cmp itr1, [_cities]
45D6:0024 7C E7                                               jl  short loc_45D6D
45D6:0026 33 F6                                               xor itr1, itr1
45D6:0028 E9 8D 00                                            jmp @@Loop_Units
45D6:002B                                                 ; ---------------------------------------------------------------------------
45D6:002B                                                 loc_45D8B:                              ; CODE XREF: Init_Overland+BEj
45D6:002B 8B C6                                               mov ax, itr1
45D6:002D B1 05                                               mov cl, 5
45D6:002F D3 E0                                               shl ax, cl
45D6:0031 C4 1E C2 9E                                         les bx, [_UNITS]
45D6:0035 03 D8                                               add bx, ax
45D6:0037 26 80 7F 02 02                                      cmp [es:bx+s_UNIT.wp], 2
45D6:003C 75 11                                               jnz short loc_45DAF
45D6:003E                                                 _UNITS[idx].world_plane == 2
45D6:003E 8B C6                                               mov ax, itr1
45D6:0040 B1 05                                               mov cl, 5
45D6:0042 D3 E0                                               shl ax, cl
45D6:0044 C4 1E C2 9E                                         les bx, [_UNITS]
45D6:0048 03 D8                                               add bx, ax
45D6:004A 26 C6 47 02 00                                      mov [es:bx+s_UNIT.wp], 0
45D6:004F                                                 loc_45DAF:                              ; CODE XREF: Init_Overland+3Cj
45D6:004F 8B C6                                               mov ax, itr1
45D6:0051 B1 05                                               mov cl, 5
45D6:0053 D3 E0                                               shl ax, cl
45D6:0055 C4 1E C2 9E                                         les bx, [_UNITS]
45D6:0059 03 D8                                               add bx, ax
45D6:005B 26 8A 47 02                                         mov al, [es:bx+s_UNIT.wp]
45D6:005F 98                                                  cbw
45D6:0060 50                                                  push ax
45D6:0061 8B C6                                               mov ax, itr1
45D6:0063 B1 05                                               mov cl, 5
45D6:0065 D3 E0                                               shl ax, cl
45D6:0067 C4 1E C2 9E                                         les bx, [_UNITS]
45D6:006B 03 D8                                               add bx, ax
45D6:006D 26 8A 47 01                                         mov al, [es:bx+s_UNIT.wy]
45D6:0071 98                                                  cbw
45D6:0072 50                                                  push ax                             ; Y_Pos
45D6:0073 8B C6                                               mov ax, itr1
45D6:0075 B1 05                                               mov cl, 5
45D6:0077 D3 E0                                               shl ax, cl
45D6:0079 C4 1E C2 9E                                         les bx, [_UNITS]
45D6:007D 03 D8                                               add bx, ax
45D6:007F 26 8A 07                                            mov al, [es:bx+s_UNIT.wx]
45D6:0082 98                                                  cbw
45D6:0083 50                                                  push ax                             ; X_Pos
45D6:0084 9A 61 00 4D 34                                      call j_IsPassableTower
45D6:0089 83 C4 06                                            add sp, 6
45D6:0089
45D6:0089
45D6:008C 3D 01 00                                            cmp ax, e_ST_TRUE
45D6:008F 75 14                                               jnz short loc_45E05
45D6:0091 8B C6                                               mov ax, itr1
45D6:0093 B1 05                                               mov cl, 5
45D6:0095 D3 E0                                               shl ax, cl
45D6:0097 C4 1E C2 9E                                         les bx, [_UNITS]
45D6:009B 03 D8                                               add bx, ax
45D6:009D 26 C7 47 14 01 00                                   mov [es:bx+s_UNIT.in_tower], e_ST_TRUE
45D6:00A3 EB 12                                               jmp short @@Next_Unit
45D6:00A5                                                 ; ---------------------------------------------------------------------------
45D6:00A5                                                 loc_45E05:                              ; CODE XREF: Init_Overland+8Fj
45D6:00A5 8B C6                                               mov ax, itr1
45D6:00A7 B1 05                                               mov cl, 5
45D6:00A9 D3 E0                                               shl ax, cl
45D6:00AB C4 1E C2 9E                                         les bx, [_UNITS]
45D6:00AF 03 D8                                               add bx, ax
45D6:00B1 26 C7 47 14 00 00                                   mov [es:bx+s_UNIT.in_tower], e_ST_FALSE
45D6:00B7                                                 @@Next_Unit:                            ; CODE XREF: Init_Overland+A3j
45D6:00B7 46                                                  inc itr1
45D6:00B8                                                 @@Loop_Units:                           ; CODE XREF: Init_Overland+28j
45D6:00B8 3B 36 92 BD                                         cmp itr1, [_units]
45D6:00BC 7D 03                                               jge short loc_45E21
45D6:00BE E9 6A FF                                            jmp loc_45D8B
45D6:00C1                                                 ; ---------------------------------------------------------------------------
45D6:00C1                                                 loc_45E21:                              ; CODE XREF: Init_Overland+BCj
45D6:00C1 C7 06 82 94 00 00                                   mov [skill_staff_locked], 0
45D6:00C7 C7 06 7E 94 00 00                                   mov [mana_staff_locked], 0
45D6:00CD C7 06 80 94 00 00                                   mov [research_staff_locked], 0
45D6:00CD
45D6:00CD
45D6:00D3 33 C0                                               xor ax, ax                          ; HUMAN_PLAYER_IDX
45D6:00D5 50                                                  push ax                             ; Player_Index
45D6:00D6 9A 25 00 74 35                                      call j_Player_Base_Casting_Skill
45D6:00DB 59                                                  pop cx
45D6:00DB
45D6:00DB
45D6:00DC A3 20 9F                                            mov [_players.Nominal_Skill], ax
45D6:00DC
45D6:00DC
45D6:00DF C7 06 48 97 00 00                                   mov [CRP_OVL_MapWindowX], 0
45D6:00E5 C7 06 46 97 00 00                                   mov [CRP_OVL_MapWindowY], 0
45D6:00EB C7 06 4C 97 00 00                                   mov [_prev_world_x], 0
45D6:00F1 C7 06 4A 97 00 00                                   mov [_prev_world_y], 0
45D6:00F7 C7 06 8A BD 00 00                                   mov [_map_x], 0
45D6:00FD C7 06 88 BD 00 00                                   mov [_map_y], 0
45D6:00FD
45D6:00FD
45D6:0103 FF 36 8C BD                                         push [_human_player_idx]            ; Player_Index
45D6:0107 9A 20 00 2F 34                                      call j_o62p01_empty_function
45D6:010C 59                                                  pop cx
45D6:010C
45D6:010C
45D6:010D C7 06 8E BD 00 00                                   mov [_unit], 0
45D6:010D
45D6:010D
45D6:0113 C4 1E C8 9C                                         les bx, [_FORTRESSES]               ; ¿ _FORTRESSES[HUMAN_PLAYER_IDX] ?
45D6:0117 26 8A 07                                            mov al, [es:bx+s_FORTRESS.wx]
45D6:011A 98                                                  cbw
45D6:011B A3 84 BD                                            mov [_active_world_x], ax
45D6:011B
45D6:011B
45D6:011E C4 1E C8 9C                                         les bx, [_FORTRESSES]
45D6:0122 26 8A 47 01                                         mov al, [es:bx+s_FORTRESS.wy]
45D6:0126 98                                                  cbw
45D6:0127 A3 82 BD                                            mov [_active_world_y], ax
45D6:0127
45D6:0127
45D6:012A C7 06 84 C0 F7 00                                   mov [_unit_window_start_x], 247     ; set to 0F7h
45D6:0130 C7 06 82 C0 4F 00                                   mov [_unit_window_start_y], 79      ; set to 4Fh
45D6:0130
45D6:0130
45D6:0136 C4 1E C8 9C                                         les bx, [_FORTRESSES]
45D6:013A 26 8A 47 02                                         mov al, [es:bx+s_FORTRESS.wp]
45D6:013E 98                                                  cbw
45D6:013F A3 86 BD                                            mov [_map_plane], ax
45D6:013F
45D6:013F
45D6:0142 9A 3E 00 23 34                                      call j_All_AI_Players_Contacted
45D6:0142
45D6:0142
45D6:0147 9A 20 00 3C 34                                      call j_Allocate_Reduced_Map__1
45D6:014C
45D6:014C
45D6:014C FF 36 86 BD                                         push [_map_plane]                   ; Plane
45D6:0150 C4 1E C8 9C                                         les bx, [_FORTRESSES]
45D6:0154 26 8A 47 01                                         mov al, [es:bx+s_FORTRESS.wy]
45D6:0158 98                                                  cbw
45D6:0159 50                                                  push ax                             ; Y_Pos
45D6:015A C4 1E C8 9C                                         les bx, [_FORTRESSES]
45D6:015E 26 8A 07                                            mov al, [es:bx+s_FORTRESS.wx]
45D6:0161 98                                                  cbw
45D6:0162 50                                                  push ax                             ; X_Pos
45D6:0163 B8 88 BD                                            mov ax, offset _map_y
45D6:0166 50                                                  push ax                             ; Retn_Y
45D6:0167 B8 8A BD                                            mov ax, offset _map_x
45D6:016A 50                                                  push ax                             ; Retn_X
45D6:016B 9A 20 00 54 34                                      call j_Center_Map
45D6:0170 83 C4 0A                                            add sp, 0Ah
45D6:0173
45D6:0173
45D6:0173 9A 57 00 4D 34                                      call j_Set_Unit_Draw_Priority       ; duplicate instructions just executed
45D6:0173                                                                                         ; by GUI_OvlMapInit
45D6:0178
45D6:0178
45D6:0178 9A 5C 00 4D 34                                      call j_Reset_Stack_Draw_Priority
45D6:017D FF 36 86 BD                                         push [_map_plane]                   ; Plane
45D6:0181 FF 36 88 BD                                         push [_map_y]                       ; TopY
45D6:0185 FF 36 8A BD                                         push [_map_x]                       ; LeftX
45D6:0189 9A 48 00 4D 34                                      call j_Set_Entities_On_Map_Window
45D6:018E 83 C4 06                                            add sp, 6
45D6:018E
45D6:018E
45D6:0191 9A B1 00 E2 33                                      call j_Cache_Graphics_Overland
45D6:0196 B8 86 BD                                            mov ax, offset _map_plane
45D6:0199 50                                                  push ax                             ; Plane@
45D6:019A B8 88 BD                                            mov ax, offset _map_y
45D6:019D 50                                                  push ax                             ; MapY@
45D6:019E B8 8A BD                                            mov ax, offset _map_x
45D6:01A1 50                                                  push ax                             ; MapX@
45D6:01A2 FF 36 8C BD                                         push [_human_player_idx]            ; Player_Index
45D6:01A6 9A 2F 00 28 34                                      call j_WIZ_NextIdleStack
45D6:01AB 83 C4 08                                            add sp, 8
45D6:01AB
45D6:01AB
45D6:01AE 9A 25 00 2A 35                                      call j_o108p02_empty_function
45D6:01AE
45D6:01AE
45D6:01B3 9A 25 00 EA 35                                      call j_All_City_Calculations
45D6:01B8
45D6:01B8
45D6:01B8 9A AD 04 46 1E                                      call Check_Release_Version
45D6:01BD 0B C0                                               or  ax, ax
45D6:01BF 75 0E                                               jnz short @@Done
45D6:01C1                                                 Check_Release_Version() != ST_FALSE
45D6:01C1 33 C0                                               xor ax, ax
45D6:01C3 BA 37 27                                            mov dx, 10039
45D6:01C6 50                                                  push ax                             ; LFSR_HI
45D6:01C7 52                                                  push dx                             ; n
45D6:01C8 9A 78 00 4D 1D                                      call Set_Random_Seed
45D6:01CD 59                                                  pop cx
45D6:01CE 59                                                  pop cx
45D6:01CF                                                 @@Done:                                 ; CODE XREF: Init_Overland+1BFj
45D6:01CF 5E                                                  pop itr1
45D6:01D0 5D                                                  pop bp
45D6:01D1 CB                                                  retf
45D6:01D1                                                 endp Init_Overland