# How to use the Bootloader in Sinapse Devices with a client application


To check bootloader app to work you need to:

## APPLICATION
Create HTTP server with Dedicated IP address and use port 80 (usually) to communication
Prepare main App. Select *.BIN outbut format
Use 0x8008000 start code address (for 32k bootloader).
2.1. In Linker script set APP beginning address: 
FLASH (rx) : ORIGIN = 0x8008000, LENGTH = 1024K
2.2. In Linker script add VERSION segment - bootloader will checking for a newer version. 
Put it here (myvars): 
.text : {
. = ALIGN;
KEEP) 
*(.text)
....
2.3. Somwere In main application add Version/Data information:
    const uint8_t __attribute__((section(".myvars"))) VERSION_NUMBER[6] = {0x01, 0x02, 0x03, 0x04, 0x05, 0x06};
        

First two byte - is Version High and Low. Other three - date (not used yet)
2.4. Remove from SystemInit() the operation of moving the table of vectors (system_stm32f4xx.c file): 
comment all "SCB->....." code
After *.BIN file creation we need to add CRC32 to the end in order to check data integrity while downloading.
Use VisualStudio xor_calc.exe command line utility to adding CRC32 
> xor_calc.exe input_file.bin (out_crc.bin will be created)
Put firmware file (with adder CRC) on HTTP server in root directory

## BOOTLODAER
In Definition.h set options:
- const_MAIN_SERVER - Address And port for GPRS modem
- HTTP_SERVER_IP - Address for WiFI module
- HTTP_SERVER_PORT - Port for WiFI module
- HTTP_SERVER_IP_03..00 - Also server Address for WiFI module but divide into a parts
- HTTP_SERVER_FW_FILENAME - Firmware filename .bin
Compile Bootlodate app (start address 0x8000000) and try to flash it with ST-LINK utility
Please Erase all chip Memory! before flash bootloader! 
Cause we need to have all 0xFFFF in Application memory area on a first stage
Load flash via GPRS takes a lot more time than WiFi case needs to init modem and initialize a TCP socket
