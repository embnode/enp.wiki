## Intro
It is enp library. It used to create user interface in embedded projects. It саn be used in C and C++ applications. It doesn't use memory allocation. And can be simple add in your project. 
Embedded node protocol can work with different interface. Such us UART, RS232, RS485, RS422, CAN.

## Features
* Low weight
* Platform independent
* No dynamic allocation required
* C99 compatibility
* There is a C ++ interface that may not be used for C programs

## File struct
| file | describe |
| ---- | ----- |
| enpdefs.c | define common operations with nodes |
| enpdefs.h | Header for enpdefs.c |
| enpprot.c | Here is done protocol functions |
| enpprot.h | Header for enpprot |
| enpapi.c | secondary functions. CRC |
| enpapi.h | header for enpapi.c |
| smpprot.c | Short message protocol. It used to CAN interface |
| smpprot.h | Header for support.c |
| c_node_root.cpp | Root node on C++  |
| c_node_root.h | Header root node |
| enp_node.h | C++ node base class  |