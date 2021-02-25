This page describes how the UNFLoader tool and USB library handles the SummerCart64 flash cart.

The SummerCart64 is a free and open source N64 flashcart created by polprzewodnikowy, fully available on his [GitHub repo](https://github.com/Polprzewodnikowy/SummerCollection). It features a very fast 480Mb/s USB FTDI chip, and works similarly to the 64Drive. The besides the source code for the hardware and firmware, your only other source for the USB protocol is this very repository (UNFLoader, that is), as the cart's developer uses UNFLoader for USB.

On the SummerCart64, reads from cartridge space are mapped to SDRAM, meaning that you can use the `osPiRead` and `osPiWrite` functions to address the different cartridge interface devices.

:warning: **All data (both sent and received) on the SummerCart64 must be 4 byte aligned.** UNFLoader and the USB library will automatically pad any data that doesn't fit this size requirement with zeroes.


### Detecting a SummerCart64 (PC side)
After probing the connected devices with `FT_GetDeviceInfoList`, check if the device description matches `"Arrow USB Blaster B"` and the ID matches `0x04036010`. If those two match, then the device *might* be the SummerCart. To be sure, you must open the device, read the EEPROM with `FT_EE_Read`, and confirm that the manufacturer matches the string `"Polprzewodnikowy"`.


### Detecting a SummerCart64 (N64 side)
Simply call `osPiReadIo`, reading from the Version Register located at `0x1E000008`. The connected device is a SummerCart64 if the returned value is equivalent to 0x53363461.


### Opening the SummerCart64's USB interface (PC side)
Open the deivce using `FT_Open`, resetting the device with `FT_ResetDevice` and setting it's timeouts to a large enough value (by default, 5000 miliseconds). Set the cart's latency timer to 0 with `FT_SetLatencyTimer`, and reset the bitmode to `0xFF` with `FT_SetBitMode`. Finally, it is recommended to purge the receive and transmission buffers with the use of the `FT_Purge` command with the mask `FT_PURGE_RX | FT_PURGE_TX`.


### The SummerCart64's USB protocol (PC side)
The SummerCart64's USB protocol is documented in [usb_pc.v](https://github.com/Polprzewodnikowy/SummerCollection/blob/b2395a4726d4090e2a858d34b008c95ea71efb91/fw/rtl/usb/usb_pc.v), in the `Command ids` section. Commands can range from 4 bytes to 12, always starting with `C` `M` and `D`, followed by a character that represents the command you want to send. You only send the exact amount of bytes required by the specific command. Some commands require you to read from USB, which you must do so with `FT_Read`. Some commands send a 4 byte reply, which will contain the 3 bytes `C` `M` and `P`, followed by a 4th byte equivalent to character of the command you sent.


### Uploading a ROM via USB
The USB upload process is done with the system turned on. The SummerCart64 has access to the IO pin that holds the switch on the voltage rail of the 4300, thus it can reset the console through USB. The upload process is quite intensive, so if you wish see how it's done, check out the `device_sendrom_sc64` function in this repo's [device_sc64.cpp](../tree/master/UNFLoader/device_sc64.cpp).


### N64->PC USB Communication
In order to send data to the connected PC, check out UNFLoader USB Library's [usb.c](../tree/master/USB%2BDebug%20Library/usb.c), specifically, the `usb_sc64_write` function. Make sure that you 4 byte align all data before sending it.

The SummerCart64 does not have a standard USB communication protocol, therefore, if you want your code to be compatible with UNFLoader, you must append the `DMA@` header to the start of your data, and the `CMPH` signal to the end.


### PC->N64 USB Communication
In order to write data to USB on the PC, check out the `device_senddata_sc64` function in UNFLoader's [device_sc64.cpp](../tree/master/UNFLoader/device_sc64.cpp). The SummerCart64 does not have a standard USB communication protocol, therefore, if you want your code to be compatible with UNFLoader, you must append the `DMA@` header to the start of your data, and the `CMPH` signal to the end.

In order to read the USB buffer on the N64, you can check out UNFLoader USB Library's [usb.c](../tree/master/USB%2BDebug%20Library/usb.c) `usb_sc64_poll` and `usb_sc64_read` function.