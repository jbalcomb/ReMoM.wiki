3590:0000                                                 ; ===========================================================================
3590:0000                                                 ; Segment type: Pure code
3590:0000                                                 segment stub125 para public 'CODE' use16
3590:0000                                                     assume cs:stub125
3590:0000                                                     assume es:nothing, ss:nothing, ds:dseg, fs:nothing, gs:nothing
3590:0000 CD 3F 00 00 00 7F 06 00 66 0A A4 00 05 00 00 00+stru_35900  = _stub_descr ptr $
3590:0000 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00     db 0CDh, 3Fh                        ; int_code
3590:0000                                                     dw 0                                ; memswap
3590:0000                                                     dd 67F00h                           ; fileoff
3590:0000                                                     dw 0A66h                            ; codesize
3590:0000                                                     dw 0A4h                             ; relsize
3590:0000                                                     dw 5                                ; nentries
3590:0000                                                     dw 0                                ; prevstub
3590:0000                                                     db 10h dup(0)                       ; workarea
3590:0020                                                 ; =============== S U B R O U T I N E =======================================
3590:0020                                                 ; Attributes: thunk
3590:0020                                                 proc j_Settings_Screen_Draw far         ; DATA XREF: Settings_Screen+281o
3590:0020 EA B8 03 FC A8                                      jmp Settings_Screen_Draw
3590:0020                                                 endp j_Settings_Screen_Draw
3590:0025                                                 ; =============== S U B R O U T I N E =======================================
3590:0025                                                 ; Attributes: thunk
3590:0025                                                 proc j_Settings_Screen far              ; CODE XREF: Load_Screen+461P
3590:0025 EA 00 00 FC A8                                      jmp Settings_Screen
3590:0025                                                 endp j_Settings_Screen
3590:002A                                                 ; =============== S U B R O U T I N E =======================================
3590:002A                                                 ; Attributes: thunk
3590:002A                                                 proc j_GAME_ResetSettings far
3590:002A EA 4E 09 FC A8                                      jmp Set_Default_Game_Settings
3590:002A                                                 endp j_GAME_ResetSettings
3590:002F                                                 ; =============== S U B R O U T I N E =======================================
3590:002F                                                 ; Attributes: thunk
3590:002F                                                 proc j_HLP_Load_Settings far
3590:002F EA 33 0A FC A8                                      jmp Set_Settings_Screen_Help_List
3590:002F                                                 endp j_HLP_Load_Settings
3590:0034                                                 ; =============== S U B R O U T I N E =======================================
3590:0034                                                 ; Attributes: thunk
3590:0034                                                 proc j_Load_MAGIC_SET far               ; CODE XREF: _main+5DP ...
3590:0034 EA 27 08 FC A8                                      jmp Load_MAGIC_SET
3590:0034                                                 endp j_Load_MAGIC_SET
3590:0034                                                 ends stub125