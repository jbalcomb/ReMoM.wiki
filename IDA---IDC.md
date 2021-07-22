# IDA - IDC

IDA Pro v5.5 IDC Scripts

? Segments to skip ?  
? always skip seg000, because it is replaced by c0l.obj ?  

stu_segment_list.idc
 - outputs CSV of segment names and start address  
stu_function_list.idc
 - outputs CSV of function names and start address

stu_segment_info.idc
 - outputs CSV of segmennt name, start addr, end addr, alignment, combination, permissions, bitness, flags, selector, ES value, CS value, SS value, DS value, FS value, GS value, type, color
stu_function_info.idc
 - outputs CSV of function name, start addr, end addr, flags, frame id, local var size, saved regs size, stack bytes purged count, frame ptr delta, color code

stu_function_rename.idc  
 - rename functions: initial underscore, for TASM C Extern; fSSNNMM for Rasm tracking  
 - skip: seg000

stu_produce.idc
 - exports all files: ASM, INC, LST, MAP, Database IDC, TypeInfo IDC  
