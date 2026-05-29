ABA4:0BD6                                                     ; =============== S U B R O U T I N E =======================================
ABA4:0BD6                                                     ; Attributes: bp-based frame
ABA4:0BD6                                                     proc Sort_Research_List far             ; CODE XREF: NX_j_Sort_Research_ListJ ...
ABA4:0BD6                                                     realm_research_incomes= word ptr -1Ah
ABA4:0BD6                                                     cost2= word ptr -0Eh
ABA4:0BD6                                                     cost1= word ptr -0Ch
ABA4:0BD6                                                     research_idx2= word ptr -0Ah
ABA4:0BD6                                                     spell_idx2= word ptr -8
ABA4:0BD6                                                     research_points= word ptr -6
ABA4:0BD6                                                     research_bonus_percentage= word ptr -4
ABA4:0BD6                                                     itr = word ptr -2
ABA4:0BD6                                                     _player_idx= word ptr  6
ABA4:0BD6                                                     count= word ptr  8
ABA4:0BD6                                                     player_idx = di
ABA4:0BD6                                                     research_idx1 = si
ABA4:0BD6 000 55                                                  push bp
ABA4:0BD7 002 8B EC                                               mov bp, sp
ABA4:0BD9 002 83 EC 1A                                            sub sp, 1Ah
ABA4:0BDC 01C 56                                                  push research_idx1
ABA4:0BDD 01E 57                                                  push player_idx
ABA4:0BDD
ABA4:0BDD
ABA4:0BDE 020 8B 7E 06                                            mov player_idx, [bp+_player_idx]
ABA4:0BDE
ABA4:0BDE
ABA4:0BE1 020 9A 25 00 69 35                                      call j_Players_Update_Magic_Power
ABA4:0BE1
ABA4:0BE1
ABA4:0BE6 020 57                                                  push player_idx                     ; Player_Index
ABA4:0BE7 022 8D 46 FA                                            lea ax, [bp+research_points]
ABA4:0BEA 022 50                                                  push ax                             ; Research@
ABA4:0BEB 024 8D 46 FC                                            lea ax, [bp+research_bonus_percentage]
ABA4:0BEE 024 50                                                  push ax                             ; Skill@
ABA4:0BEF 026 8D 46 FC                                            lea ax, [bp+research_bonus_percentage]
ABA4:0BF2 026 50                                                  push ax                             ; Mana@
ABA4:0BF3 028 9A 70 00 69 35                                      call j_Player_Magic_Power_Distribution
ABA4:0BF8 028 83 C4 08                                            add sp, 8
ABA4:0BF8
ABA4:0BF8
ABA4:0BFB 020 C7 46 FE 00 00                                      mov [bp+itr], 0
ABA4:0C00 020 EB 48                                               jmp short loc_AC68A
ABA4:0C02                                                     ; ---------------------------------------------------------------------------
ABA4:0C02                                                     loc_AC642:                              ; CODE XREF: Sort_Research_List+78j
ABA4:0C02 020 8B 46 FE                                            mov ax, [bp+itr]
ABA4:0C05 020 BA 28 00                                            mov dx, e_NUM_SPELLS_PER_MAGIC_REALM
ABA4:0C08 020 F7 EA                                               imul dx
ABA4:0C0A 020 40                                                  inc ax                              ; BUG: research bonus calculated using an arbitrary
ABA4:0C0A                                                                                             ; spell of the realm, which won't always include all
ABA4:0C0A                                                                                             ; relevant bonuses, and may also add wrong ones
ABA4:0C0B 020 50                                                  push ax                             ; Spell_Index
ABA4:0C0C 022 57                                                  push player_idx                     ; Player_Index
ABA4:0C0D 024 9A 7A 00 69 35                                      call j_Player_Spell_Research_Bonus
ABA4:0C12 024 59                                                  pop cx
ABA4:0C13 022 59                                                  pop cx
ABA4:0C14 020 89 46 FC                                            mov [bp+research_bonus_percentage], ax
ABA4:0C14
ABA4:0C14
ABA4:0C17 020 33 C0                                               xor ax, ax
ABA4:0C19 020 BA 64 00                                            mov dx, 100
ABA4:0C1C 020 50                                                  push ax
ABA4:0C1D 022 52                                                  push dx                             ; divisor
ABA4:0C1E 024 8B 46 FA                                            mov ax, [bp+research_points]
ABA4:0C21 024 99                                                  cwd
ABA4:0C22 024 50                                                  push ax
ABA4:0C23 026 8B 46 FC                                            mov ax, [bp+research_bonus_percentage]
ABA4:0C26 026 52                                                  push dx
ABA4:0C27 028 99                                                  cwd
ABA4:0C28 028 59                                                  pop cx
ABA4:0C29 026 5B                                                  pop bx
ABA4:0C2A 024 9A FE 05 00 10                                      call LXMUL@                         ; #2 * #3 / #1
ABA4:0C2F 024 52                                                  push dx
ABA4:0C30 026 50                                                  push ax                             ; dividend
ABA4:0C31 028 9A 34 06 00 10                                      call LDIV@                          ; #2 * #3 / #1
ABA4:0C36 028 8B 56 FA                                            mov dx, [bp+research_points]
ABA4:0C39 028 03 D0                                               add dx, ax
ABA4:0C3B 028 8B 5E FE                                            mov bx, [bp+itr]
ABA4:0C3E 028 D1 E3                                               shl bx, 1
ABA4:0C40 028 8D 46 E6                                            lea ax, [bp+realm_research_incomes]
ABA4:0C43 028 03 D8                                               add bx, ax
ABA4:0C45 028 89 17                                               mov [bx], dx
ABA4:0C45
ABA4:0C45
ABA4:0C47 028 FF 46 FE                                            inc [bp+itr]
ABA4:0C4A                                                     loc_AC68A:                              ; CODE XREF: Sort_Research_List+2Aj
ABA4:0C4A 028 83 7E FE 06                                         cmp [bp+itr], 6
ABA4:0C4E 028 7C B2                                               jl  short loc_AC642
ABA4:0C50 028 C7 46 F6 01 00                                      mov [bp+research_idx2], 1
ABA4:0C55 028 E9 38 02                                            jmp loc_AC8D0
ABA4:0C58                                                     ; ---------------------------------------------------------------------------
ABA4:0C58                                                     loc_AC698:                              ; CODE XREF: Sort_Research_List+2C2j
ABA4:0C58 028 8B C7                                               mov ax, player_idx
ABA4:0C5A 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0C5D 028 F7 EA                                               imul dx
ABA4:0C5F 028 8B 56 F6                                            mov dx, [bp+research_idx2]
ABA4:0C62 028 D1 E2                                               shl dx, 1
ABA4:0C64 028 03 C2                                               add ax, dx
ABA4:0C66 028 8B D8                                               mov bx, ax
ABA4:0C68 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0C6C 028 89 46 F8                                            mov [bp+spell_idx2], ax
ABA4:0C6C
ABA4:0C6C
ABA4:0C6F 028 8B 46 F6                                            mov ax, [bp+research_idx2]
ABA4:0C72 028 48                                                  dec ax
ABA4:0C73 028 8B F0                                               mov research_idx1, ax
ABA4:0C73
ABA4:0C73
ABA4:0C75 028 8B C7                                               mov ax, player_idx
ABA4:0C77 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0C7A 028 F7 EA                                               imul dx
ABA4:0C7C 028 8B D6                                               mov dx, research_idx1
ABA4:0C7E 028 D1 E2                                               shl dx, 1
ABA4:0C80 028 03 C2                                               add ax, dx
ABA4:0C82 028 8B D8                                               mov bx, ax
ABA4:0C84 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0C88 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0C8B 028 F7 EA                                               imul dx
ABA4:0C8D 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0C91 028 03 D8                                               add bx, ax
ABA4:0C93 028 26 8A 47 17                                         mov al, [es:bx+s_SPELL_DATA.magic_realm]
ABA4:0C97 028 98                                                  cbw
ABA4:0C98 028 D1 E0                                               shl ax, 1
ABA4:0C9A 028 8D 56 E6                                            lea dx, [bp+realm_research_incomes]
ABA4:0C9D 028 03 C2                                               add ax, dx
ABA4:0C9F 028 8B D8                                               mov bx, ax
ABA4:0CA1 028 83 3F 00                                            cmp [word ptr bx], 0
ABA4:0CA4 028 75 24                                               jnz short loc_AC70A
ABA4:0CA6 028 8B C7                                               mov ax, player_idx
ABA4:0CA8 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0CAB 028 F7 EA                                               imul dx
ABA4:0CAD 028 8B D6                                               mov dx, research_idx1
ABA4:0CAF 028 D1 E2                                               shl dx, 1
ABA4:0CB1 028 03 C2                                               add ax, dx
ABA4:0CB3 028 8B D8                                               mov bx, ax
ABA4:0CB5 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0CB9 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0CBC 028 F7 EA                                               imul dx
ABA4:0CBE 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0CC2 028 03 D8                                               add bx, ax
ABA4:0CC4 028 26 8B 47 1C                                         mov ax, [es:bx+s_SPELL_DATA.research_cost]
ABA4:0CC8 028 EB 52                                               jmp short loc_AC75C
ABA4:0CCA                                                     ; ---------------------------------------------------------------------------
ABA4:0CCA                                                     loc_AC70A:                              ; CODE XREF: Sort_Research_List+CEj
ABA4:0CCA 028 8B C7                                               mov ax, player_idx
ABA4:0CCC 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0CCF 028 F7 EA                                               imul dx
ABA4:0CD1 028 8B D6                                               mov dx, research_idx1
ABA4:0CD3 028 D1 E2                                               shl dx, 1
ABA4:0CD5 028 03 C2                                               add ax, dx
ABA4:0CD7 028 8B D8                                               mov bx, ax
ABA4:0CD9 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0CDD 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0CE0 028 F7 EA                                               imul dx
ABA4:0CE2 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0CE6 028 03 D8                                               add bx, ax
ABA4:0CE8 028 26 8A 47 17                                         mov al, [es:bx+s_SPELL_DATA.magic_realm]
ABA4:0CEC 028 98                                                  cbw
ABA4:0CED 028 D1 E0                                               shl ax, 1
ABA4:0CEF 028 8D 56 E6                                            lea dx, [bp+realm_research_incomes]
ABA4:0CF2 028 03 C2                                               add ax, dx
ABA4:0CF4 028 50                                                  push ax
ABA4:0CF5 02A 8B C7                                               mov ax, player_idx
ABA4:0CF7 02A BA C8 04                                            mov dx, size s_WIZARD
ABA4:0CFA 02A F7 EA                                               imul dx
ABA4:0CFC 02A 8B D6                                               mov dx, research_idx1
ABA4:0CFE 02A D1 E2                                               shl dx, 1
ABA4:0D00 02A 03 C2                                               add ax, dx
ABA4:0D02 02A 8B D8                                               mov bx, ax
ABA4:0D04 02A 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0D08 02A BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0D0B 02A F7 EA                                               imul dx
ABA4:0D0D 02A C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0D11 02A 03 D8                                               add bx, ax
ABA4:0D13 02A 26 8B 47 1C                                         mov ax, [es:bx+s_SPELL_DATA.research_cost]
ABA4:0D17 02A 33 D2                                               xor dx, dx
ABA4:0D19 02A 5B                                                  pop bx
ABA4:0D1A 028 F7 37                                               div [word ptr bx]
ABA4:0D1C                                                     loc_AC75C:                              ; CODE XREF: Sort_Research_List+F2j
ABA4:0D1C 028 89 46 F4                                            mov [bp+cost1], ax
ABA4:0D1C
ABA4:0D1C
ABA4:0D1F 028 8B 46 F8                                            mov ax, [bp+spell_idx2]
ABA4:0D22 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0D25 028 F7 EA                                               imul dx
ABA4:0D27 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0D2B 028 03 D8                                               add bx, ax
ABA4:0D2D 028 26 8A 47 17                                         mov al, [es:bx+s_SPELL_DATA.magic_realm]
ABA4:0D31 028 98                                                  cbw
ABA4:0D32 028 D1 E0                                               shl ax, 1
ABA4:0D34 028 8D 56 E6                                            lea dx, [bp+realm_research_incomes]
ABA4:0D37 028 03 C2                                               add ax, dx
ABA4:0D39 028 8B D8                                               mov bx, ax
ABA4:0D3B 028 83 3F 00                                            cmp [word ptr bx], 0
ABA4:0D3E 028 75 14                                               jnz short loc_AC794
ABA4:0D40
ABA4:0D40                                                     if(realm_research_incomes[spell_data_table[spell_idx2].magic_realm] == 0)
ABA4:0D40
ABA4:0D40 028 8B 46 F8                                            mov ax, [bp+spell_idx2]
ABA4:0D43 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0D46 028 F7 EA                                               imul dx
ABA4:0D48 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0D4C 028 03 D8                                               add bx, ax
ABA4:0D4E 028 26 8B 47 1C                                         mov ax, [es:bx+s_SPELL_DATA.research_cost]
ABA4:0D52 028 EB 32                                               jmp short loc_AC7C6
ABA4:0D54                                                     ; ---------------------------------------------------------------------------
ABA4:0D54                                                     loc_AC794:                              ; CODE XREF: Sort_Research_List+168j
ABA4:0D54 028 8B 46 F8                                            mov ax, [bp+spell_idx2]
ABA4:0D57 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0D5A 028 F7 EA                                               imul dx
ABA4:0D5C 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0D60 028 03 D8                                               add bx, ax
ABA4:0D62 028 26 8A 47 17                                         mov al, [es:bx+s_SPELL_DATA.magic_realm]
ABA4:0D66 028 98                                                  cbw
ABA4:0D67 028 D1 E0                                               shl ax, 1
ABA4:0D69 028 8D 56 E6                                            lea dx, [bp+realm_research_incomes]
ABA4:0D6C 028 03 C2                                               add ax, dx
ABA4:0D6E 028 50                                                  push ax
ABA4:0D6F 02A 8B 46 F8                                            mov ax, [bp+spell_idx2]
ABA4:0D72 02A BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0D75 02A F7 EA                                               imul dx
ABA4:0D77 02A C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0D7B 02A 03 D8                                               add bx, ax
ABA4:0D7D 02A 26 8B 47 1C                                         mov ax, [es:bx+s_SPELL_DATA.research_cost]
ABA4:0D81 02A 33 D2                                               xor dx, dx
ABA4:0D83 02A 5B                                                  pop bx
ABA4:0D84 028 F7 37                                               div [word ptr bx]
ABA4:0D86                                                     loc_AC7C6:                              ; CODE XREF: Sort_Research_List+17Cj
ABA4:0D86 028 89 46 F2                                            mov [bp+cost2], ax
ABA4:0D89 028 E9 DB 00                                            jmp loc_AC8A7
ABA4:0D8C                                                     ; ---------------------------------------------------------------------------
ABA4:0D8C                                                     loc_AC7CC:                              ; CODE XREF: Sort_Research_List+29Ej
ABA4:0D8C 028 8B C7                                               mov ax, player_idx
ABA4:0D8E 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0D91 028 F7 EA                                               imul dx
ABA4:0D93 028 8B D6                                               mov dx, research_idx1
ABA4:0D95 028 D1 E2                                               shl dx, 1
ABA4:0D97 028 03 C2                                               add ax, dx
ABA4:0D99 028 8B D8                                               mov bx, ax
ABA4:0D9B 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0D9F 028 50                                                  push ax
ABA4:0DA0 02A 8B C7                                               mov ax, player_idx
ABA4:0DA2 02A BA C8 04                                            mov dx, size s_WIZARD
ABA4:0DA5 02A F7 EA                                               imul dx
ABA4:0DA7 02A 8B D6                                               mov dx, research_idx1
ABA4:0DA9 02A D1 E2                                               shl dx, 1
ABA4:0DAB 02A 03 C2                                               add ax, dx
ABA4:0DAD 02A 8B D8                                               mov bx, ax
ABA4:0DAF 02A 58                                                  pop ax
ABA4:0DB0 028 89 87 00 9F                                         mov [(_players.research_spells+2)+bx], ax
ABA4:0DB0
ABA4:0DB0
ABA4:0DB4 028 4E                                                  dec research_idx1
ABA4:0DB4
ABA4:0DB4
ABA4:0DB5 028 83 FE FF                                            cmp research_idx1, -1
ABA4:0DB8 028 7F 03                                               jg  short loc_AC7FD
ABA4:0DBA 028 E9 AA 00                                            jmp loc_AC8A7
ABA4:0DBD                                                     ; ---------------------------------------------------------------------------
ABA4:0DBD                                                     loc_AC7FD:                              ; CODE XREF: Sort_Research_List+1E2j
ABA4:0DBD 028 8B C7                                               mov ax, player_idx
ABA4:0DBF 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0DC2 028 F7 EA                                               imul dx
ABA4:0DC4 028 8B D6                                               mov dx, research_idx1
ABA4:0DC6 028 D1 E2                                               shl dx, 1
ABA4:0DC8 028 03 C2                                               add ax, dx
ABA4:0DCA 028 8B D8                                               mov bx, ax
ABA4:0DCC 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0DD0 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0DD3 028 F7 EA                                               imul dx
ABA4:0DD5 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0DD9 028 03 D8                                               add bx, ax
ABA4:0DDB 028 26 8A 47 17                                         mov al, [es:bx+s_SPELL_DATA.magic_realm]
ABA4:0DDF 028 98                                                  cbw
ABA4:0DE0 028 D1 E0                                               shl ax, 1
ABA4:0DE2 028 8D 56 E6                                            lea dx, [bp+realm_research_incomes]
ABA4:0DE5 028 03 C2                                               add ax, dx
ABA4:0DE7 028 8B D8                                               mov bx, ax
ABA4:0DE9 028 83 3F 00                                            cmp [word ptr bx], 0
ABA4:0DEC 028 75 24                                               jnz short loc_AC852
ABA4:0DEE 028 8B C7                                               mov ax, player_idx
ABA4:0DF0 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0DF3 028 F7 EA                                               imul dx
ABA4:0DF5 028 8B D6                                               mov dx, research_idx1
ABA4:0DF7 028 D1 E2                                               shl dx, 1
ABA4:0DF9 028 03 C2                                               add ax, dx
ABA4:0DFB 028 8B D8                                               mov bx, ax
ABA4:0DFD 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0E01 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0E04 028 F7 EA                                               imul dx
ABA4:0E06 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0E0A 028 03 D8                                               add bx, ax
ABA4:0E0C 028 26 8B 47 1C                                         mov ax, [es:bx+s_SPELL_DATA.research_cost]
ABA4:0E10 028 EB 52                                               jmp short loc_AC8A4
ABA4:0E12                                                     ; ---------------------------------------------------------------------------
ABA4:0E12                                                     loc_AC852:                              ; CODE XREF: Sort_Research_List+216j
ABA4:0E12 028 8B C7                                               mov ax, player_idx
ABA4:0E14 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0E17 028 F7 EA                                               imul dx
ABA4:0E19 028 8B D6                                               mov dx, research_idx1
ABA4:0E1B 028 D1 E2                                               shl dx, 1
ABA4:0E1D 028 03 C2                                               add ax, dx
ABA4:0E1F 028 8B D8                                               mov bx, ax
ABA4:0E21 028 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0E25 028 BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0E28 028 F7 EA                                               imul dx
ABA4:0E2A 028 C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0E2E 028 03 D8                                               add bx, ax
ABA4:0E30 028 26 8A 47 17                                         mov al, [es:bx+s_SPELL_DATA.magic_realm]
ABA4:0E34 028 98                                                  cbw
ABA4:0E35 028 D1 E0                                               shl ax, 1
ABA4:0E37 028 8D 56 E6                                            lea dx, [bp+realm_research_incomes]
ABA4:0E3A 028 03 C2                                               add ax, dx
ABA4:0E3C 028 50                                                  push ax
ABA4:0E3D 02A 8B C7                                               mov ax, player_idx
ABA4:0E3F 02A BA C8 04                                            mov dx, size s_WIZARD
ABA4:0E42 02A F7 EA                                               imul dx
ABA4:0E44 02A 8B D6                                               mov dx, research_idx1
ABA4:0E46 02A D1 E2                                               shl dx, 1
ABA4:0E48 02A 03 C2                                               add ax, dx
ABA4:0E4A 02A 8B D8                                               mov bx, ax
ABA4:0E4C 02A 8B 87 FE 9E                                         mov ax, [_players.research_spells+bx]
ABA4:0E50 02A BA 24 00                                            mov dx, size s_SPELL_DATA
ABA4:0E53 02A F7 EA                                               imul dx
ABA4:0E55 02A C4 1E 2C 91                                         les bx, [spell_data_table]
ABA4:0E59 02A 03 D8                                               add bx, ax
ABA4:0E5B 02A 26 8B 47 1C                                         mov ax, [es:bx+s_SPELL_DATA.research_cost]
ABA4:0E5F 02A 33 D2                                               xor dx, dx
ABA4:0E61 02A 5B                                                  pop bx
ABA4:0E62 028 F7 37                                               div [word ptr bx]
ABA4:0E64                                                     loc_AC8A4:                              ; CODE XREF: Sort_Research_List+23Aj
ABA4:0E64 028 89 46 F4                                            mov [bp+cost1], ax
ABA4:0E67                                                     loc_AC8A7:                              ; CODE XREF: Sort_Research_List+1B3j ...
ABA4:0E67 028 83 FE FF                                            cmp research_idx1, -1
ABA4:0E6A 028 7E 0B                                               jle short loc_AC8B7
ABA4:0E6C 028 8B 46 F4                                            mov ax, [bp+cost1]
ABA4:0E6F 028 3B 46 F2                                            cmp ax, [bp+cost2]
ABA4:0E72 028 7E 03                                               jle short loc_AC8B7
ABA4:0E74 028 E9 15 FF                                            jmp loc_AC7CC
ABA4:0E77                                                     ; ---------------------------------------------------------------------------
ABA4:0E77                                                     loc_AC8B7:                              ; CODE XREF: Sort_Research_List+294j ...
ABA4:0E77 028 8B C7                                               mov ax, player_idx
ABA4:0E79 028 BA C8 04                                            mov dx, size s_WIZARD
ABA4:0E7C 028 F7 EA                                               imul dx
ABA4:0E7E 028 8B D6                                               mov dx, research_idx1
ABA4:0E80 028 D1 E2                                               shl dx, 1
ABA4:0E82 028 03 C2                                               add ax, dx
ABA4:0E84 028 8B 56 F8                                            mov dx, [bp+spell_idx2]
ABA4:0E87 028 8B D8                                               mov bx, ax
ABA4:0E89 028 89 97 00 9F                                         mov [(_players.research_spells+2)+bx], dx
ABA4:0E89
ABA4:0E89
ABA4:0E8D 028 FF 46 F6                                            inc [bp+research_idx2]
ABA4:0E90                                                     loc_AC8D0:                              ; CODE XREF: Sort_Research_List+7Fj
ABA4:0E90 028 8B 46 F6                                            mov ax, [bp+research_idx2]
ABA4:0E93 028 3B 46 08                                            cmp ax, [bp+count]
ABA4:0E96 028 7D 03                                               jge short @@Done
ABA4:0E98 028 E9 BD FD                                            jmp loc_AC698
ABA4:0E9B                                                     ; ---------------------------------------------------------------------------
ABA4:0E9B                                                     @@Done:                                 ; CODE XREF: Sort_Research_List+2C0j
ABA4:0E9B 028 5F                                                  pop player_idx
ABA4:0E9C 026 5E                                                  pop research_idx1
ABA4:0E9D 024 8B E5                                               mov sp, bp
ABA4:0E9F 00A 5D                                                  pop bp
ABA4:0EA0 008 CB                                                  retf
ABA4:0EA0                                                     endp Sort_Research_List