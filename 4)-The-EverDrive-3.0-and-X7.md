This page describes how the UNFLoader tool and USB library handles the EverDrive flash carts.

The EverDrive 3.0 and X7 are made by KRIKzz, with the X7 still being sold [on his website](https://krikzz.com/store/home/55-everdrive-64-x7.html). It features a slower 1MB/s USB FTDI chip, and all documentation is available solely through the official OS code on [KRIKzz's git page](https://github.com/krikzz/ED64/tree/master/ED64-XIO). There is a current ongoing effort by NetworkFusion to improve [the documentation](https://github.com/krikzz/ED64/blob/master/docs/table_of_contents.md) for the cart.

Unlike the 64Drive, the EverDrive must first be booted into for USB functions to work. This is because the initial ROM loading process has to be done through whatever OS is currently running on the cart. For simplification reasons, this wiki page will assume you are using either KRIKzz's OS, or NetworkFusion's unofficial OS (which uses the same OS USB protocol as KRIKzz's).


### Differences between 3.0 and X7
As of the 3.04 update, the EverDrive 3.0 and X7 do not have any major differences in their USB protocol. Originally, the two were completely different and code had to be written to handle both carts seperately, but that update has since then simplified it, making the 3.0's addresses and communication protocol match the X7's.


### The EverDrive's USB protocol (PC side)
The EverDrive's USB protocol is implemented by the OS, and is only used before/during the ROM USB upload process. All commands begin with `'c'`, `'m'`, `'d'`, followed by a fourth byte which dictates the command (check the OS source code for a list of commands). Afterwards, 4 bytes are used for the address, 4 for the size, and 4 more for any extra arguments. 16 bytes must be always sent.


### Detecting an EverDrive (PC side)
Unlike the 64Drive, the EverDrive's `FT_DEVICE_LIST_INFO_NODE` doesn't not contain useful information, with the description being `"FT245R USB FIFO"` and the ID being `0x04036001`. Instead, we must send the `'t'` command (with the size, address and extra arguments being irrelevant). If the device replies back 16 bytes, with the third byte being an `'r'`, then an EverDrive is connected.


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


### Uploading a ROM via USB
TODO


### N64->PC USB Communication
TODO


### PC->N64 USB Communication
TODO