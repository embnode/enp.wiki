Storing data in non-volatile memory is very useful and necessary feature for embedded projects.
ENP library allow use different non-volatile memory (etc. external NAND, NOR or internal flash memory). 
Some field in the nodes can have a property ENP_CONST. This fields will be saved in non-volatile memory when you will save configuration. I can not use this feature if you want.

## Data storing interface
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

#### Example implementation storing functions for STM32

```C
/**
 * @brief  Erasing data in the memory.
 * @param  uint32_t startAddr, uint32_t stopAddr - range of address for erasing
 * @retval HAL status
 */
uint8_t ENP_FlashErase(uint32_t startAddr, uint32_t stopAddr) {
  uint8_t ret = 0;
  FLASH_EraseInitTypeDef EraseInit;
  uint32_t sectorError = 0;
  flashLocation_t location;
  EraseInit.TypeErase = FLASH_TYPEERASE_SECTORS;
  EraseInit.VoltageRange = FLASH_VOLTAGE_RANGE_4;
  EraseInit.NbSectors = 1;
  while (startAddr <= stopAddr)
    if (!GetLocation(&location, startAddr)) {
      EraseInit.Banks = location.bank;
      EraseInit.Sector = location.sector;
      HAL_FLASH_Unlock();
      HAL_StatusTypeDef status = HAL_FLASHEx_Erase(&EraseInit, &sectorError);
      HAL_FLASH_Lock();
      if (status != HAL_OK) {
        ret = 1;
        break;
      }
      startAddr += SECTOR_SIZE;
    }

  return ret;
}

uint8_t ENP_FlashWrite(void* dst, const void* ptr, int size) {
  uint8_t* pSrc = (uint8_t*)ptr;
  uint8_t* pFlash = (uint8_t*)dst;
  uint32_t dataAddr = reinterpret_cast<uint32_t>(pSrc);
  uint32_t flashAddr = reinterpret_cast<uint32_t>(pFlash);
  uint32_t offset = 0;

  // unlock
  if (HAL_FLASH_Unlock() == HAL_OK) {
    // запись
    while (size > 0) {
      dataAddr = reinterpret_cast<uint32_t>(pSrc + offset);
      flashAddr = reinterpret_cast<uint32_t>(pFlash + offset);
      if (size >= PROG_SIZE_IN_BYTE) {
        HAL_FLASH_Program(FLASH_TYPEPROGRAM_FLASHWORD, flashAddr, dataAddr);
      } else {
        memcpy(flashBuff, pFlash + offset, PROG_SIZE_IN_BYTE);
        memcpy(flashBuff, pSrc + offset, size);
        dataAddr = reinterpret_cast<uint32_t>(flashBuff);
        HAL_FLASH_Program(FLASH_TYPEPROGRAM_FLASHWORD, flashAddr, dataAddr);
      }
      offset += PROG_SIZE_IN_BYTE;
      size -= PROG_SIZE_IN_BYTE;
    }
  }
  // lock
  HAL_FLASH_Lock();

  return 1;
}
```