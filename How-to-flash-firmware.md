## Flash tool for Windows:

For ESP8266:

You can download the windows flash tool (for Esp8266) [HERE](http://bbs.doit.am/forum.php?mod=viewthread&tid=196&extra=page%3D1). This tool is official Espressif flash tool.

![](https://camo.githubusercontent.com/f60a376691ab4d029439c43563d64a3e63d390d5/687474703a2f2f7777332e73696e61696d672e636e2f6d773639302f393939626162653367773166326a653465323031326a323075383068733762322e6a7067)
You can also use esptool to flash the bin files on Linux, instead of Espressif flash tool.

For ESP32:

Download the flash tool (for Esp32) [HERE](https://www.dropbox.com/s/mvd84fgfu8imbro/ESP31_FLASH_DOWNLOAD_TOOL_V1.0.1.zip?dl=0)

![](https://camo.githubusercontent.com/d01e1a2e548c97f18e941d83823a251baea4a8cf/687474703a2f2f7777312e73696e61696d672e636e2f6d773639302f393939626162653367773166337371316a747835696a32306a763069357161302e6a7067)

## Flash address

The images flash to the address list below:

For ESP8266:

blank.bin --> 0xfe000
esp_init_data_default.bin -- > 0x7c000
0x00000.bin --> 0x00000
0x40000.bin --> 0x40000

For ESP32:

* blank.bin --> 0xfe000
* boot.bin --> 0x00000
* drom0.bin --> 0x04000
* irom0_flash.bin --> 0x40000

Note: The baudrate to flash for Esp32 must be 230400, while the default baudrate for Esp8266 is 115200, this can be changed.