5315:08DD                                                 proc Next_Unit_Nearest_Available far    ; CODE XREF: NX_j_Next_Unit_Nearest_AvailableJ ...
5315:08DD                                                 uu_flag= word ptr -16h
5315:08DD                                                 tried_other_plane= word ptr -14h
5315:08DD                                                 itr_wait_units= word ptr -12h
5315:08DD                                                 Closest_Active_Unit= word ptr -10h
5315:08DD                                                 Closest_Active_Dist= word ptr -0Eh
5315:08DD                                                 Closest_Waiting_Unit= word ptr -0Ch
5315:08DD                                                 Closest_Waiting_Dist= word ptr -0Ah
5315:08DD                                                 itr_units= word ptr -8
5315:08DD                                                 delta_distance= word ptr -6
5315:08DD                                                 all_done_none_available= word ptr -4
5315:08DD                                                 done= word ptr -2
5315:08DD                                                 player_idx= word ptr  6
5315:08DD                                                 map_plane@= word ptr  8
5315:08DD                                                 _DI_map_plane = di
5315:08DD                                                 _SI_unit_idx = si
5315:08DD 55                                                  push bp
5315:08DE 8B EC                                               mov bp, sp
5315:08E0 83 EC 16                                            sub sp, 16h
5315:08E3 56                                                  push _SI_unit_idx
5315:08E4 57                                                  push _DI_map_plane
5315:08E4
5315:08E4
5315:08E5 C7 46 F6 E8 03                                      mov [bp+Closest_Waiting_Dist], 1000
5315:08EA C7 46 F4 FF FF                                      mov [bp+Closest_Waiting_Unit], -1
5315:08EF C7 46 F2 E8 03                                      mov [bp+Closest_Active_Dist], 1000
5315:08F4 C7 46 F0 FF FF                                      mov [bp+Closest_Active_Unit], -1
5315:08F4
5315:08F4
5315:08F9 C7 46 EC 00 00                                      mov [bp+tried_other_plane], e_ST_FALSE
5315:08F9
5315:08F9
5315:08FE 8B 5E 08                                            mov bx, [bp+map_plane@]
5315:0901 8B 3F                                               mov _DI_map_plane, [bx]
5315:0901
5315:0901
5315:0903 C7 46 EA FF FF                                      mov [bp+uu_flag], e_ST_UNDEFINED
5315:0903
5315:0903
5315:0908 C7 46 FC 00 00                                      mov [bp+all_done_none_available], e_ST_FALSE
5315:0908
5315:0908
5315:090D C7 46 FE 00 00                                      mov [bp+done], e_ST_FALSE
5315:090D
5315:090D
5315:0912 C7 46 F8 00 00                                      mov [bp+itr_units], 0
5315:0917 E9 2C 02                                            jmp @@NextUnitIndex
5315:091A                                                 ; ---------------------------------------------------------------------------
5315:091A                                                 loc_53A6A:                              ; CODE XREF: Next_Unit_Nearest_Available+26Fj
5315:091A 8B 76 F8                                            mov _SI_unit_idx, [bp+itr_units]
5315:091A
5315:091A
5315:091D 8B C6                                               mov ax, _SI_unit_idx
5315:091F B1 05                                               mov cl, 5
5315:0921 D3 E0                                               shl ax, cl
5315:0923 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0927 03 D8                                               add bx, ax
5315:0929 26 8A 47 03                                         mov al, [es:bx+s_UNIT.owner_idx]
5315:092D 98                                                  cbw
5315:092E 3B 46 06                                            cmp ax, [bp+player_idx]
5315:0931 74 03                                               jz  short loc_53A86
5315:0933                                                 @@Jmp1_Check_Itr_Units:
5315:0933 E9 DD 00                                            jmp @@Check_Itr_Units
5315:0936                                                 ; ---------------------------------------------------------------------------
5315:0936                                                 loc_53A86:                              ; CODE XREF: Next_Unit_Nearest_Available+54j
5315:0936 8B C6                                               mov ax, _SI_unit_idx
5315:0938 B1 05                                               mov cl, 5
5315:093A D3 E0                                               shl ax, cl
5315:093C C4 1E C2 9E                                         les bx, [_UNITS]
5315:0940 03 D8                                               add bx, ax
5315:0942 26 8A 47 02                                         mov al, [es:bx+s_UNIT.wp]
5315:0946 98                                                  cbw
5315:0947 3B C7                                               cmp ax, _DI_map_plane
5315:0949 74 16                                               jz  short loc_53AB1
5315:094B 8B C6                                               mov ax, _SI_unit_idx
5315:094D B1 05                                               mov cl, 5
5315:094F D3 E0                                               shl ax, cl
5315:0951 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0955 03 D8                                               add bx, ax
5315:0957 26 83 7F 14 01                                      cmp [es:bx+s_UNIT.in_tower], e_ST_TRUE
5315:095C 74 03                                               jz  short loc_53AB1
5315:095E                                                 ; __linkproc__ Jmp2_Check_Itr_Units
5315:095E                                                 @@Jmp2_Check_Itr_Units:
5315:095E E9 B2 00                                            jmp @@Check_Itr_Units
5315:0961                                                 ; ---------------------------------------------------------------------------
5315:0961                                                 loc_53AB1:                              ; CODE XREF: Next_Unit_Nearest_Available+6Cj ...
5315:0961 8B C6                                               mov ax, _SI_unit_idx
5315:0963 B1 05                                               mov cl, 5
5315:0965 D3 E0                                               shl ax, cl
5315:0967 C4 1E C2 9E                                         les bx, [_UNITS]
5315:096B 03 D8                                               add bx, ax
5315:096D 26 80 7F 03 FF                                      cmp [es:bx+s_UNIT.owner_idx], e_ST_UNDEFINED_DB
5315:0972 75 03                                               jnz short loc_53AC7
5315:0974                                                 @@Jmp3_Check_Itr_Units:
5315:0974 E9 9C 00                                            jmp @@Check_Itr_Units
5315:0977                                                 ; ---------------------------------------------------------------------------
5315:0977                                                 loc_53AC7:                              ; CODE XREF: Next_Unit_Nearest_Available+95j
5315:0977 8B C6                                               mov ax, _SI_unit_idx
5315:0979 B1 05                                               mov cl, 5
5315:097B D3 E0                                               shl ax, cl
5315:097D C4 1E C2 9E                                         les bx, [_UNITS]
5315:0981 03 D8                                               add bx, ax
5315:0983 26 80 7F 07 00                                      cmp [es:bx+s_UNIT.Finished], e_ST_FALSE
5315:0988 74 03                                               jz  short loc_53ADD
5315:098A                                                 @@Jmp4_Check_Itr_Units:
5315:098A E9 86 00                                            jmp @@Check_Itr_Units
5315:098D                                                 ; ---------------------------------------------------------------------------
5315:098D                                                 loc_53ADD:                              ; CODE XREF: Next_Unit_Nearest_Available+ABj
5315:098D B8 3C 00                                            mov ax, e_WORLD_WIDTH
5315:0990 50                                                  push ax                             ; World Grid Width
5315:0991 8B C6                                               mov ax, _SI_unit_idx
5315:0993 B1 05                                               mov cl, 5
5315:0995 D3 E0                                               shl ax, cl
5315:0997 C4 1E C2 9E                                         les bx, [_UNITS]
5315:099B 03 D8                                               add bx, ax
5315:099D 26 8A 47 01                                         mov al, [es:bx+s_UNIT.wy]
5315:09A1 98                                                  cbw
5315:09A2 50                                                  push ax                             ; y2
5315:09A3 8B C6                                               mov ax, _SI_unit_idx
5315:09A5 B1 05                                               mov cl, 5
5315:09A7 D3 E0                                               shl ax, cl
5315:09A9 C4 1E C2 9E                                         les bx, [_UNITS]
5315:09AD 03 D8                                               add bx, ax
5315:09AF 26 8A 07                                            mov al, [es:bx+s_UNIT.wx]
5315:09B2 98                                                  cbw
5315:09B3 50                                                  push ax                             ; x2
5315:09B4 FF 36 82 BD                                         push [_active_world_y]              ; y1
5315:09B8 FF 36 84 BD                                         push [_active_world_x]              ; x1
5315:09BC 9A 48 01 F0 1D                                      call Delta_XY_With_Wrap
5315:09C1 83 C4 0A                                            add sp, 0Ah
5315:09C1
5315:09C1
5315:09C4 89 46 FA                                            mov [bp+delta_distance], ax
5315:09C4
5315:09C4
5315:09C7 8B C6                                               mov ax, _SI_unit_idx
5315:09C9 B1 05                                               mov cl, 5
5315:09CB D3 E0                                               shl ax, cl
5315:09CD C4 1E C2 9E                                         les bx, [_UNITS]
5315:09D1 03 D8                                               add bx, ax
5315:09D3 26 8A 47 0B                                         mov al, [es:bx+s_UNIT.Status]
5315:09D7 98                                                  cbw
5315:09D8 3D 05 00                                            cmp ax, us_Wait                     ; 'MoM Demo': WAIT
5315:09DB 74 0E                                               jz  short @@UnitStatusWait
5315:09DD
5315:09DD                                                 _UNITS[unit_idx].Status != US_Wait
5315:09DD
5315:09DD 3D 08 00                                            cmp ax, us_Purify
5315:09E0 74 07                                               jz  short @@Jmp5_Check_Itr_Units
5315:09E2
5315:09E2                                                 Status != Wait
5315:09E2
5315:09E2                                                 Status != Purify
5315:09E2
5315:09E2
5315:09E2
5315:09E2 3D 64 00                                            cmp ax, us_Unknown_100
5315:09E5 74 17                                               jz  short @@Jmp6_Check_Itr_Units
5315:09E7
5315:09E7                                                 Status != Wait
5315:09E7
5315:09E7                                                 Status != Purify
5315:09E7
5315:09E7                                                 Status != Unknown
5315:09E7
5315:09E7 EB 17                                               jmp short loc_53B50
5315:09E9                                                 ; ---------------------------------------------------------------------------
5315:09E9
5315:09E9                                                 _UNITS[unit_idx].Status != US_Wait
5315:09E9
5315:09E9                                                 _UNITS[unit_idx].Status == US_Purify
5315:09E9
5315:09E9                                                 @@Jmp5_Check_Itr_Units:                 ; CODE XREF: Next_Unit_Nearest_Available+103j
5315:09E9 EB 28                                               jmp short @@Check_Itr_Units
5315:09EB                                                 ; ---------------------------------------------------------------------------
5315:09EB                                                 _UNITS[unit_idx].Status == US_Wait
5315:09EB                                                 @@UnitStatusWait:                       ; CODE XREF: Next_Unit_Nearest_Available+FEj
5315:09EB 8B 46 F6                                            mov ax, [bp+Closest_Waiting_Dist]
5315:09EE 3B 46 FA                                            cmp ax, [bp+delta_distance]
5315:09F1 7E 09                                               jle short @@Jmp8_Check_Itr_Units
5315:09F3 8B 46 FA                                            mov ax, [bp+delta_distance]
5315:09F6 89 46 F6                                            mov [bp+Closest_Waiting_Dist], ax
5315:09F6
5315:09F6
5315:09F9 89 76 F4                                            mov [bp+Closest_Waiting_Unit], _SI_unit_idx
5315:09FC                                                 @@Jmp8_Check_Itr_Units:                 ; CODE XREF: Next_Unit_Nearest_Available+114j
5315:09FC EB 15                                               jmp short @@Check_Itr_Units
5315:09FE                                                 ; ---------------------------------------------------------------------------
5315:09FE
5315:09FE                                                 Status != Wait
5315:09FE
5315:09FE                                                 Status != Purify
5315:09FE
5315:09FE                                                 Status == US_Unknown_100
5315:09FE
5315:09FE                                                 @@Jmp6_Check_Itr_Units:                 ; CODE XREF: Next_Unit_Nearest_Available+108j
5315:09FE EB 13                                               jmp short @@Check_Itr_Units
5315:0A00                                                 ; ---------------------------------------------------------------------------
5315:0A00                                                 loc_53B50:                              ; CODE XREF: Next_Unit_Nearest_Available+10Aj
5315:0A00 8B 46 F2                                            mov ax, [bp+Closest_Active_Dist]
5315:0A03 3B 46 FA                                            cmp ax, [bp+delta_distance]
5315:0A06 7E 09                                               jle short @@Jmp7_Check_Itr_Units
5315:0A08 8B 46 FA                                            mov ax, [bp+delta_distance]
5315:0A0B 89 46 F2                                            mov [bp+Closest_Active_Dist], ax
5315:0A0E 89 76 F0                                            mov [bp+Closest_Active_Unit], _SI_unit_idx
5315:0A11                                                 @@Jmp7_Check_Itr_Units:                 ; CODE XREF: Next_Unit_Nearest_Available+129j
5315:0A11 EB 00                                               jmp short $+2
5315:0A13                                                 @@Check_Itr_Units:                      ; CODE XREF: Next_Unit_Nearest_Available:@@Jmp1_Check_Itr_Unitsj ...
5315:0A13 FF 46 F8                                            inc [bp+itr_units]
5315:0A13
5315:0A13
5315:0A16 8B 46 F8                                            mov ax, [bp+itr_units]
5315:0A19 3B 06 92 BD                                         cmp ax, [_units]
5315:0A1D 74 03                                               jz  short @@UseNearestUnits
5315:0A1F
5315:0A1F                                                 unit_idx != _unit
5315:0A1F
5315:0A1F E9 24 01                                            jmp @@NextUnitIndex
5315:0A22                                                 ; ---------------------------------------------------------------------------
5315:0A22                                                 @@UseNearestUnits:                      ; CODE XREF: Next_Unit_Nearest_Available+140j
5315:0A22 83 7E F0 FF                                         cmp [bp+Closest_Active_Unit], e_ST_UNDEFINED
5315:0A26 74 03                                               jz  short loc_53B7B
5315:0A28
5315:0A28                                                 Closest_Active_Unit != ST_UNDEFINED
5315:0A28
5315:0A28 E9 DB 00                                            jmp loc_53C56
5315:0A2B                                                 ; ---------------------------------------------------------------------------
5315:0A2B                                                 Closest_Active_Unit != -1
5315:0A2B                                                 loc_53B7B:                              ; CODE XREF: Next_Unit_Nearest_Available+149j
5315:0A2B 83 7E F4 FF                                         cmp [bp+Closest_Waiting_Unit], e_ST_UNDEFINED
5315:0A2F 75 43                                               jnz short loc_53BC4
5315:0A31 83 7E EC 01                                         cmp [bp+tried_other_plane], e_ST_TRUE
5315:0A35 75 0C                                               jnz short loc_53B93
5315:0A37 C7 46 FE 01 00                                      mov [bp+done], e_ST_TRUE
5315:0A37
5315:0A37
5315:0A3C C7 46 FC 01 00                                      mov [bp+all_done_none_available], e_ST_TRUE
5315:0A41 EB 2E                                               jmp short loc_53BC1
5315:0A43                                                 ; ---------------------------------------------------------------------------
5315:0A43                                                 loc_53B93:                              ; CODE XREF: Next_Unit_Nearest_Available+158j
5315:0A43 C7 46 EC 01 00                                      mov [bp+tried_other_plane], e_ST_TRUE
5315:0A48 8B C7                                               mov ax, _DI_map_plane
5315:0A4A 40                                                  inc ax
5315:0A4B BB 02 00                                            mov bx, 2
5315:0A4E 99                                                  cwd
5315:0A4F F7 FB                                               idiv bx
5315:0A51 8B FA                                               mov _DI_map_plane, dx
5315:0A53 C7 46 F6 E8 03                                      mov [bp+Closest_Waiting_Dist], 1000
5315:0A58 C7 46 F4 FF FF                                      mov [bp+Closest_Waiting_Unit], e_ST_UNDEFINED
5315:0A5D C7 46 F2 E8 03                                      mov [bp+Closest_Active_Dist], 1000
5315:0A62 C7 46 F0 FF FF                                      mov [bp+Closest_Active_Unit], e_ST_UNDEFINED
5315:0A67 C7 46 EA FF FF                                      mov [bp+uu_flag], e_ST_UNDEFINED
5315:0A6C C7 46 F8 00 00                                      mov [bp+itr_units], 0
5315:0A71                                                 loc_53BC1:                              ; CODE XREF: Next_Unit_Nearest_Available+164j
5315:0A71 E9 90 00                                            jmp loc_53C54
5315:0A74                                                 ; ---------------------------------------------------------------------------
5315:0A74
5315:0A74                                                 Closest_Waiting_Unit != ST_UNDEFINED
5315:0A74
5315:0A74                                                 loc_53BC4:                              ; CODE XREF: Next_Unit_Nearest_Available+152j
5315:0A74 83 FF 02                                            cmp _DI_map_plane, 2
5315:0A77 75 02                                               jnz short loc_53BCB
5315:0A79 33 FF                                               xor _DI_map_plane, _DI_map_plane
5315:0A7B                                                 loc_53BCB:                              ; CODE XREF: Next_Unit_Nearest_Available+19Aj
5315:0A7B 8B 5E 08                                            mov bx, [bp+map_plane@]
5315:0A7E 89 3F                                               mov [bx], _DI_map_plane
5315:0A7E
5315:0A7E
5315:0A80 8B 46 F4                                            mov ax, [bp+Closest_Waiting_Unit]
5315:0A83 A3 8E BD                                            mov [_unit], ax
5315:0A83
5315:0A83
5315:0A86 C7 46 FE 01 00                                      mov [bp+done], e_ST_TRUE
5315:0A86
5315:0A86
5315:0A8B A1 8E BD                                            mov ax, [_unit]
5315:0A8E B1 05                                               mov cl, 5
5315:0A90 D3 E0                                               shl ax, cl
5315:0A92 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0A96 03 D8                                               add bx, ax
5315:0A98 26 8A 07                                            mov al, [es:bx+s_UNIT.wx]
5315:0A9B 98                                                  cbw
5315:0A9C A3 84 BD                                            mov [_active_world_x], ax
5315:0A9C
5315:0A9C
5315:0A9F A1 8E BD                                            mov ax, [_unit]
5315:0AA2 B1 05                                               mov cl, 5
5315:0AA4 D3 E0                                               shl ax, cl
5315:0AA6 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0AAA 03 D8                                               add bx, ax
5315:0AAC 26 8A 47 01                                         mov al, [es:bx+s_UNIT.wy]
5315:0AB0 98                                                  cbw
5315:0AB1 A3 82 BD                                            mov [_active_world_y], ax
5315:0AB1
5315:0AB1
5315:0AB4 C7 46 EE 00 00                                      mov [bp+itr_wait_units], 0
5315:0AB9 EB 40                                               jmp short loc_53C4B
5315:0ABB                                                 ; ---------------------------------------------------------------------------
5315:0ABB                                                 loc_53C0B:                              ; CODE XREF: Next_Unit_Nearest_Available+225j
5315:0ABB 8B 46 EE                                            mov ax, [bp+itr_wait_units]
5315:0ABE B1 05                                               mov cl, 5
5315:0AC0 D3 E0                                               shl ax, cl
5315:0AC2 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0AC6 03 D8                                               add bx, ax
5315:0AC8 26 8A 47 03                                         mov al, [es:bx+s_UNIT.owner_idx]
5315:0ACC 98                                                  cbw
5315:0ACD 3B 46 06                                            cmp ax, [bp+player_idx]
5315:0AD0 75 26                                               jnz short loc_53C48
5315:0AD2 8B 46 EE                                            mov ax, [bp+itr_wait_units]
5315:0AD5 B1 05                                               mov cl, 5
5315:0AD7 D3 E0                                               shl ax, cl
5315:0AD9 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0ADD 03 D8                                               add bx, ax
5315:0ADF 26 80 7F 0B 05                                      cmp [es:bx+s_UNIT.Status], us_Wait  ; 'MoM Demo': WAIT
5315:0AE4 75 12                                               jnz short loc_53C48
5315:0AE6 8B 46 EE                                            mov ax, [bp+itr_wait_units]
5315:0AE9 B1 05                                               mov cl, 5
5315:0AEB D3 E0                                               shl ax, cl
5315:0AED C4 1E C2 9E                                         les bx, [_UNITS]
5315:0AF1 03 D8                                               add bx, ax
5315:0AF3 26 C6 47 0B 00                                      mov [es:bx+s_UNIT.Status], us_Ready ; 'MoM Demo': NO ORDERS
5315:0AF8                                                 loc_53C48:                              ; CODE XREF: Next_Unit_Nearest_Available+1F3j ...
5315:0AF8 FF 46 EE                                            inc [bp+itr_wait_units]
5315:0AFB                                                 loc_53C4B:                              ; CODE XREF: Next_Unit_Nearest_Available+1DCj
5315:0AFB 8B 46 EE                                            mov ax, [bp+itr_wait_units]
5315:0AFE 3B 06 92 BD                                         cmp ax, [_units]
5315:0B02 7C B7                                               jl  short loc_53C0B
5315:0B04                                                 loc_53C54:                              ; CODE XREF: Next_Unit_Nearest_Available:loc_53BC1j
5315:0B04 EB 40                                               jmp short @@NextUnitIndex
5315:0B06                                                 ; ---------------------------------------------------------------------------
5315:0B06
5315:0B06                                                 Closest_Active_Unit != ST_UNDEFINED
5315:0B06
5315:0B06                                                 loc_53C56:                              ; CODE XREF: Next_Unit_Nearest_Available+14Bj
5315:0B06 C7 46 FE 01 00                                      mov [bp+done], e_ST_TRUE
5315:0B06
5315:0B06
5315:0B0B 83 FF 02                                            cmp _DI_map_plane, 2
5315:0B0E 75 02                                               jnz short loc_53C62
5315:0B10 33 FF                                               xor _DI_map_plane, _DI_map_plane
5315:0B12                                                 loc_53C62:                              ; CODE XREF: Next_Unit_Nearest_Available+231j
5315:0B12 8B 5E 08                                            mov bx, [bp+map_plane@]
5315:0B15 89 3F                                               mov [bx], _DI_map_plane
5315:0B15
5315:0B15
5315:0B17 8B 46 F0                                            mov ax, [bp+Closest_Active_Unit]
5315:0B1A A3 8E BD                                            mov [_unit], ax
5315:0B1A
5315:0B1A
5315:0B1D A1 8E BD                                            mov ax, [_unit]
5315:0B20 B1 05                                               mov cl, 5
5315:0B22 D3 E0                                               shl ax, cl
5315:0B24 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0B28 03 D8                                               add bx, ax
5315:0B2A 26 8A 07                                            mov al, [es:bx+s_UNIT.wx]
5315:0B2D 98                                                  cbw
5315:0B2E A3 84 BD                                            mov [_active_world_x], ax
5315:0B2E
5315:0B2E
5315:0B31 A1 8E BD                                            mov ax, [_unit]
5315:0B34 B1 05                                               mov cl, 5
5315:0B36 D3 E0                                               shl ax, cl
5315:0B38 C4 1E C2 9E                                         les bx, [_UNITS]
5315:0B3C 03 D8                                               add bx, ax
5315:0B3E 26 8A 47 01                                         mov al, [es:bx+s_UNIT.wy]
5315:0B42 98                                                  cbw
5315:0B43 A3 82 BD                                            mov [_active_world_y], ax
5315:0B46                                                 @@NextUnitIndex:                        ; CODE XREF: Next_Unit_Nearest_Available+3Aj ...
5315:0B46 83 7E FE 00                                         cmp [bp+done], e_ST_FALSE
5315:0B4A 75 03                                               jnz short @@Done
5315:0B4C E9 CB FD                                            jmp loc_53A6A
5315:0B4F                                                 ; ---------------------------------------------------------------------------
5315:0B4F                                                 @@Done:                                 ; CODE XREF: Next_Unit_Nearest_Available+26Dj
5315:0B4F 8B 46 FC                                            mov ax, [bp+all_done_none_available]
5315:0B4F
5315:0B4F
5315:0B52 EB 00                                               jmp short $+2
5315:0B52
5315:0B52
5315:0B54 5F                                                  pop _DI_map_plane
5315:0B55 5E                                                  pop _SI_unit_idx
5315:0B56 8B E5                                               mov sp, bp
5315:0B58 5D                                                  pop bp
5315:0B59 CB                                                  retf
5315:0B59                                                 endp Next_Unit_Nearest_Available
