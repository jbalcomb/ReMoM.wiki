4558:05AA 56                                                  push _SI_FileHandle
4558:05AB B8 01 00                                            mov ax, 1
4558:05AE 50                                                  push ax                             ; nitems
4558:05AF B8 02 00                                            mov ax, 2
4558:05B2 50                                                  push ax                             ; size
4558:05B3 33 C0                                               xor ax, ax
4558:05B5 50                                                  push ax                             ; buffer_sgmt
4558:05B6 B8 8E BD                                            mov ax, offset _unit
4558:05B9 50                                                  push ax                             ; ptr
4558:05BA 9A 78 00 9A 16                                      call gfread
4558:05BF 83 C4 0A                                            add sp, 0Ah

169A:0078                                                 proc gfread far                         ; CODE XREF: UU_GUI_LoadClickFile+32P ...
169A:0078                                                 ptr = dword ptr  6
169A:0078                                                 size= word ptr  0Ah
169A:0078                                                 nitems= word ptr  0Ch
169A:0078                                                 uu_file_handle= word ptr  0Eh
169A:0078 55                                                  push bp
169A:0079 8B EC                                               mov bp, sp
169A:0079
169A:0079
169A:007B 8B 46 0A                                            mov ax, [bp+size]
169A:007E F7 6E 0C                                            imul [bp+nitems]
169A:0081 A3 E6 E5                                            mov [_gf_bsize], ax
169A:0081
169A:0081
169A:0084 83 7E 08 00                                         cmp [word ptr bp+ptr+2], 0
169A:0088 75 05                                               jnz short loc_16A2F
169A:008A 8C D8                                               mov ax, ds
169A:008C 89 46 08                                            mov [word ptr bp+ptr+2], ax
169A:008F                                                 loc_16A2F:                              ; CODE XREF: gfread+10j
169A:008F 1E                                                  push ds
169A:008F
169A:008F
169A:0090 8B 1E E8 E5                                         mov bx, [_gf_fhandle]
169A:0094 8B 0E E6 E5                                         mov cx, [_gf_bsize]
169A:0098 8B 46 08                                            mov ax, [word ptr bp+ptr+2]
169A:009B 8E D8                                               mov ds, ax
169A:009D 8B 56 06                                            mov dx, [word ptr bp+ptr]
169A:00A0 B4 3F                                               mov ah, 3Fh
169A:00A2 CD 21                                               int 21h                             ; DOS - 2+ - READ FROM FILE WITH HANDLE
169A:00A2                                                                                         ; BX = file handle, CX = number of bytes to read
169A:00A2                                                                                         ; DS:DX -> buffer
169A:00A4 1F                                                  pop ds
169A:00A4
169A:00A4
169A:00A5 5D                                                  pop bp
169A:00A6 CB                                                  retf
169A:00A6                                                 endp gfread
