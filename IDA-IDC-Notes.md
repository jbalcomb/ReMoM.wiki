# IDA - IDC - Notes

---

Message()  

MinEA()  
#define MinEA()                 GetLongPrm(INF_MIN_EA)  
#define INF_MIN_EA      43              // int32;   The lowest address used in the program  

MaxEA()  
#define MaxEA()                 GetLongPrm(INF_MAX_EA)  
#define INF_MAX_EA      47              // int32;   The highest address used in the program - 1  

BeginEA()  
#define BeginEA()               GetLongPrm(INF_BEGIN_EA)  
#define INF_BEGIN_EA    39              // int32;   Linear address of program entry point  

NextAddr()  
long NextAddr(long ea); // returns next defined address  

NextHead()  
long NextHead (long ea, long maxea); // returns next defined item address  

FirstSeg()  
NextSeg()  
NextFunction()  

SegName()  
GetSegmentAttr()  

GetFunctionName()  
GetFunctionAttr()  

NameEx()  
    string NameEx(long from, long ea);  // get visible name of the byte  
GetTrueNameEx()  
    string GetTrueNameEx(long from, long ea);  // get true name of the byte  
MakeNameEx()  
    success MakeNameEx(long ea, string name, long flags);  // returns: 1-ok, 0-failure  

GetIdbPath()  
fopen()  
ftell()  
fclose()  

---

## Loops:  
### FOR EACH:
#### Address
#### Head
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
