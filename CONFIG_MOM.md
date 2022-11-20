# CONFIG.MOM

created by INSTALL.EXE  
file is 20 bytes, but only 18 are read in the MoM code  
mouse & keyboard config options is ignored - hard-coded in the MoM code  

```c
struct CONFIG_DATA //; (sizeof=0x12, standard type)
{
    int M_IO;
    int M_HW;
    int M_IRQ;
    int D_IO;
    int D_HW;
    int D_IRQ;
    int D_DMA;
    int Unused_0E;
    int Unused_10;
};
```
