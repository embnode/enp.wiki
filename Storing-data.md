Storing data in non-volatile memory is very useful and necessary feature for embedded projects.
ENP library allow use different non-volatile memory (etc. external NAND, NOR or internal flash memory). 
I can not use this feature if you want.

### Parameters storing
Enp library have global parameters. (device id, change firmware flag). In the code it is ENP_Pars_t. It is shared struct for main application and bootloader.  
For saving nodes data you have to use ENP_Save function. If a field in a node marked ENP_CONST property it function will save it field in non-volatile memory. Your application can restore fields using ENP_LoadNode function.

### Data storing interface
For storing data you have to implement two function ENP_FlashWrite and ENP_FlashErase. 
This function defined as weak. A weak symbol denotes a specially annotated symbol during linking of Executable and Linkable Format (ELF) object files. By default, without any annotation, a symbol in an object file is strong. During linking, a strong symbol can override a weak symbol of the same name. In contrast, two strong symbols that share a name yield a link error during link-time. When linking a binary executable, a weakly declared symbol does not need a definition. In comparison, (by default) a declared strong symbol without a definition triggers an undefined symbol link error.
```C
__weak uint8_t ENP_FlashWrite(void* dst, const void* ptr, int size) {
  return 0;
}

__weak uint8_t ENP_FlashErase(uint32_t startAddr, uint32_t stopAddr) {
  return 0;
}
```
### Using internal flash memory
In microcontrollers embedded memory using for storing firmware. When you start build you project compiller create object files from source file. After it is done prorgamm has to linking. Linker decide where in the flash memory firmware will be stored. You can select memory regions for storage the firmware and the user data. Different compilers have different tool for this task. Below is example allocating region using gcc linker script:

```
/* Specify the memory areas */
MEMORY
{
RAM (xrw)      : ORIGIN = 0x20000000, LENGTH = 128K
CCMRAM (rw)      : ORIGIN = 0x10000000, LENGTH = 64K
FLASH (rx)      : ORIGIN = 0x8000000, LENGTH = 1024K - 128K
USRCONFIG (rx)    : ORIGIN = 0x80E0000, LENGTH = 128K
}
/* Define output sections */
SECTIONS
{
...
  /* Initialized data sections goes into RAM, load LMA copy after code */
  .data : 
  {
    . = ALIGN(4);
    _sdata = .;        /* create a global symbol at data start */
    *(.data)           /* .data sections */
    *(.data*)          /* .data* sections */

    . = ALIGN(4);
    _edata = .;        /* define a global symbol at data end */
  } >RAM AT> FLASH

  /* User config block */
  .usr_config (NOLOAD) :
  {
    . = ALIGN(4);
    KEEP (*(.usr_config))  /* system data block */
  } > USRCONFIG
}
```
In your code you should use attributes before declarate type.  
Below is example for gcc compiler:
```C
__attribute__((section(".usr_config"))) ENP_FlashDataChunk_t ENP_FlashConfig;
```

