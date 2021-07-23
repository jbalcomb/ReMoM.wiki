# IDA - IDC - Notes

---

Message()  

MinEA()  
MaxEA()  
BeginEA()  
FirstSeg()  

NextSeg()  
NextFunction()  

SegName()  
GetSegmentAttr()  

GetFunctionName()  
GetFunctionAttr()  

MakeNameEx()  

GetIdbPath()  
fopen()  
ftell()  
fclose()  

---

## Loops:  
### FOR EACH:
#### Segment
#### Function

## Rename:

MakeNameEx()  
success MakeNameEx(long ea, string name, long flags);  // returns: 1-ok, 0-failure  


## Configuration:

## File I/O
file_name = GetIdbPath();
file_name = substr( file_name, 0, strstr( file_name, "." ) ) + "_funcs" + ".csv";
file_handle = fopen(file_name, "w");
file_cursor_position = ftell(file_handle);
fclose(file_handle);
