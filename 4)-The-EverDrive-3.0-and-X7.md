This page describes how the UNFLoader tool and USB library handles the EverDrive flash carts.

The EverDrive 3.0 and X7 are made by KRIKzz, with the X7 still being sold [on his website](https://krikzz.com/store/home/55-everdrive-64-x7.html). It features a slower 1MB/s USB FTDI chip, and all documentation is available solely through the official OS code on [KRIKzz's git page](https://github.com/krikzz/ED64/tree/master/ED64-XIO). There is a current ongoing effort by NetworkFusion to improve [the documentation](https://github.com/krikzz/ED64/blob/master/docs/table_of_contents.md) for the cart.

Unlike the 64Drive, the EverDrive must first be booted into for USB functions to work. This is because the initial ROM loading process has to be done through whatever OS is currently running on the cart. For simplification reasons, this wiki page will assume you are using either KRIKzz's OS, or NetworkFusion's unofficial OS (which uses the same OS USB protocol as KRIKzz's). However, an SD card is not a requirement for loading ROMs through USB!


### Differences between 3.0 and X7
As of the 3.04 update, the EverDrive 3.0 and X7 do not have any major differences in their USB protocol. Originally, the two were completely different and code had to be written to handle both carts seperately, but that update has since then simplified it, making the 3.0's addresses and communication protocol match the X7's.


### Detecting an EverDrive (PC side)
Unlike the 64Drive, the EverDrive's `FT_DEVICE_LIST_INFO_NODE` does not contain useful information, with the description being `"FT245R USB FIFO"` and the ID being `0x04036001`. Instead, we must send the `'t'` command (with the size, address and extra arguments being irrelevant). If the device replies back 16 bytes, with the third byte being an `'r'`, then an EverDrive is connected.


### Detecting a EverDrive (N64 side)
Unlike the 64Drive, the EverDrive does not feature a magic value which we can read from easily [by design](https://twitter.com/krikzz/status/1318309612593045505). In order to detect whether the game is running on an EverDrive, you need to write `0xAA55` to the register located at `0xBF808004` using `osPiStartDma`, and then by writing the same data to the PI directly, like so:
* Write the data to `0xA4600000`
* Write the address (`0xBF808004`) to `0xA4600004`. A full list of addresses is available in the ED OS source code.
* Write the length/512-1 to `0xA460000C`

:warning: When reading from EverDrive registers, write the length to `0xA4600008` instead.

Once the key has been written, read from the register located at `0xBF800014`. The return value should be `0xED640008` if a 3.0 is present, or `0xED640013` if an X7 is instead.
Writing to random registers is a bit of a risky thing, but it is how the ED is designed. Therefore, the EverDrive is checked last in the USB library in order to avoid crashing other flashcarts. In practice, writing to these addresses hasn't caused problems for the 64Drive, but the potential is always there...


### Opening the EverDrive's USB interface (PC side)
Open the deivce using `FT_Open`, resetting the device with `FT_ResetDevice` and setting it's timeouts to a large enough value (by default, 500 miliseconds). Finally, it is recommended to purge the receive and transmission buffers with the use of the `FT_Purge` command with the mask `FT_PURGE_RX | FT_PURGE_TX`.


### The EverDrive's USB protocol (PC side)
The EverDrive's USB protocol is implemented by the OS, and is only used before/during the ROM USB upload process. All commands begin with `'c'`, `'m'`, `'d'`, followed by a fourth byte which dictates the command (check the OS source code for a list of commands). Afterwards, 4 bytes are used for the address, 4 for the size, and 4 more for any extra arguments. 16 bytes must be always sent.


### Uploading a ROM via USB
If the ROM is less than 1MB, the `c` command with `0x10000000` and `0x100000 + 4096` as arguments must be sent, as well as the `t` command right after. The ED will echo back 16 bytes as an acknowledgement. This is to ensure that the ED will know to pad the ROM. Afterwards, the `W` command can be sent, once again with `0x10000000` and the actual size of the ROM (with padding if needed) as arguments. Now the ROM can be uploaded with `FT_Write` calls. Once finished, you must send the `s` command to boot the ROM. It is recommended that the pifboot command be sent with a delay after the ROM has been fully uploaded, to prevent any problems with the boot process.

If you wish to change the savetype through USB, the save values must be appended to the ROM itself (It is recommended that you make a copy of the ROM and upload the copy, so that you can modify the header without affecting the original ROM). To do so, modify byte `0x3C` with `0x45` (ASCII value for `E`) and modify byte `0x3D` with `0x44` (ASCII value for `D`). This tells the EverDrive that the ROM will contain extra information in the offset `0x3F`. The high nibble will represent which save type to use (The full table of values can be accessed [here](https://github.com/N64-tools/ED64/blob/develop/docs/rom_config_database.md), while the low nibble with represent whether to use the Real Time Clock or not (`0x01` for `true`, `0x00` for `false`. Using the value `0x02` will state that your ROM is region free). Once the save value has been set, you must send 256 bytes with the filename that will be used to store the save file in. The filename should preferably match your ROM, and should not have an extension attached. The save file will only be created if any save data is actually made.


### N64->PC USB Communication
In order to send data to the connected PC, you can check out the source code to ED64-XIO in KRIKzz's git repo, specifically, the function `sysPI_wr` in [sys.c](https://github.com/krikzz/ED64/blob/master/ED64-XIO/src/sys.c), and `bi_reg_wr` + `bi_usb_wr` in [bios.c](https://github.com/krikzz/ED64/blob/master/ED64-XIO/src/bios.c). Make sure that you 16 byte align all data before sending it.

The EverDrive does not have a standard USB communication protocol, therefore, if you want your code to be compatible with UNFLoader, you must append the `DMA@` header to the start of your data, and the `CMPH` signal to the end.


### PC->N64 USB Communication
On the PC side, simply just `FT_Write` data to USB as everything should be handled by the executing ROM. The EverDrive does not have a standard USB communication protocol, therefore, if you want your code to be compatible with UNFLoader, you must append the `DMA@` header to the start of your data, and the `CMPH` signal to the end.

In order to read the USB buffer on the N64, you can check out the source code to ED64-XIO in KRIKzz's git repo, specifically, the function `sysPI_rd` in [sys.c](https://github.com/krikzz/ED64/blob/master/ED64-XIO/src/sys.c), and `bi_reg_rd` + `bi_usb_rd` in [bios.c](https://github.com/krikzz/ED64/blob/master/ED64-XIO/src/bios.c). Make sure that you 16 byte align all data before sending it.