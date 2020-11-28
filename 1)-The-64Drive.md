The 64Drive is a flashcart developed by marshallh and sold on his [retroactive](http://retroactive.be/) website. It features a very fast 8MB/s USB FTDI chip, and [very extensive documentation](http://64drive.retroactive.be/dl.php?id=hardwarespec/). The 64Drive's USB hardware only works if the cart is running firmware versions 2.05 and above. The 64Drive is available in two different hardware revisions, Hardware 1 and Hardware 2 (Denoted hereafter as HW1 and HW2 respectively)

On the 64Drive, reads from cartridge space are mapped to SDRAM, meaning that you can use the `osPiRead` and `osPiWrite` functions to address the different cartridge interface devices.

### Differences between Hardware 1 and 2 revisions
HW1 runs in Asynchronous mode while HW2 runs in Synchronous. For USB communication, HW2 features a mode called "Extended Address", which allows the 64Drive to support ROMs up to 256MB in size. This functionality, while convenient (as will be clear in a later chapter), has not been put to use in UNFLoader.

### Detecting a 64Drive
After probing the connected devices with `FT_GetDeviceInfoList`, it is a matter comparing the `Description` and `ID` values of the `FT_DEVICE_LIST_INFO_NODE` to see if they match up with any of the following:
|     | Description (String) | ID (DWORD) |
|-----|----------------------|------------|
| HW1 | 64drive USB device A | 0x4036010  |
| HW2 | 64drive USB device   | 0x4036014  |

### Opening a 64Drive's USB interface
Open the deivce using `FT_Open`, resetting the device with `FT_ResetDevice` and setting it's timeouts to a large enough value (by default, 5000 miliseconds). If the HW2 is being used, synchronous mode is set by using `FT_SetBitMode` on `FT_BITMODE_RESET` and `FT_BITMODE_SYNC_FIFO` with mask value of `0xFF`. Finally, it is recommended to purge the receive and transmission buffers with the use of the `FT_Purge` command with the mask `FT_PURGE_RX | FT_PURGE_TX`.

### 64Drive USB protocol
As explained in the [hardware specification](http://64drive.retroactive.be/dl.php?id=hardwarespec/), the 64Drive uses a command based protocol for communication. Everything you need to know about the available commands are already explained there on pages 15 to 21.

### Uploading a ROM via USB
To upload a ROM, the N64 must be turned off and the USB must be connected. The 64Drive does not set the CIC and savetypes by default, and therefore these must be sent with the `0x72` and `0x70` commands respectively. The 0x20 command is then used to upload the ROM itself.

### N64->PC USB Communication
TODO

### PC->N64 USB Communication
TODO