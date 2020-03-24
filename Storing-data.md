Storing data in non-volatile memory is very useful and necessary feature for embedded projects.
ENP library allow use different non-volatile memory (etc. external NAND, NOR or internal flash memory). 
Some field in the nodes can have a property ENP_CONST. This fields will be saved in non-volatile memory when you will save configuration. I can not use this feature if you want.

### Parameters storing
Enp library have global parameters. (device id, change firmware flag). In the code it is ENP_Pars_t. It is shared struct for main application and bootloader.  
For saving nodes data you have to use ENP_Save function. If a field in a node marked ENP_CONST property it function will save it field in non-volatile memory. Your application can restore ENP_CONST fields using ENP_LoadNode function.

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