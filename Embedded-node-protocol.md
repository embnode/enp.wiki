# Intro
Protocol ENP (Embedded Node Protocol) is transport level protocol according OSI model.

# Features
1. It works on serial interface (etc. RS232, RS485, RS422, UART)
2. Checksum protection
3. Long payload capability
4. Identification request and responce packets

# Packet struct
| header | ID | CMD | Lenght | Paylod | CRC16 |
| ------ | ------ | ------ | ------ | ------ | ------ |
| 2 byte | 2 byte | 1 byte | 2 byte | 0...65535 byte | 2 byte |

### Header
For request packet header is 0xFACE. For response it is 0xCEFA

### ID
It is id device in ENP network. Some device can be reserved (etc. id = 65535 for bootloader device).  
Recomendation for assignment device id:  
Gateway devices (etc. USB<->CAN, ethernet bridge)  
17000 ... 18000  
Reserved for developers  
0...100  

### CMD
| CMD | Discription|
| ------ | ------ |
| 0x01 | Get number of nodes |
| 0x02 | Get node device properties |
| 0x03 | Get node variable properties |
| 0x04 | Get number of error nodes |
| 0x10 | Get variable |
| 0x11 | Set variable |
| 0x41 | User defined packet |
| 0x42 | Write firmware |
| 0x43 | Inintialization of firmware write |
| 0x44 | Firmware has been written |
| 0x50 | Filesystem pack |

### Lenght
It is the lenght of the payload in bytes.
### Paylod
Is is the data in the Embeddded node packet.
### CRC16
A cyclic redundancy check (CRC) is an error-detecting code commonly used in digital networks and storage devices to detect accidental changes to raw data. Blocks of data entering these systems get a short check value attached, based on the remainder of a polynomial division of their contents. In the Embedded node protocol is used CRC16. For inint value for CRC16 calculation used 0xFFFF.
