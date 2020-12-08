This page describes how the UNFLoader tool and USB library handles the EverDrive flash carts.

The EverDrive 3.0 and X7 are made by KRIKzz, with the X7 still being sold [on his website](https://krikzz.com/store/home/55-everdrive-64-x7.html). It features a slower 1MB/s USB FTDI chip, and all documentation is available solely through sample code on [KRIKzz's git page](https://github.com/krikzz/ED64/tree/master/ED64-XIO). There is a current ongoing effort by NetworkFusion to improve [the documentation](https://github.com/krikzz/ED64/blob/master/docs/table_of_contents.md) for the cart.

Unlike the 64Drive, the EverDrive must first be booted into for USB functions to work. This is because the initial ROM loading process has to be done through whatever OS is currently running on the EverDrive. For simplification reasons, this wiki page will assume you are using either KRIKzz's OS, or NetworkFusion's unofficial OS (which uses the same initial OS USB protocol as KRIKzz's).


### Differences between 3.0 and X7
As of the 3.04 update, the EverDrive 3.0 and X7 do not have any major differences in their USB protocol. Originally, the two were completely different and code had to be written to handle both carts seperately, but that update has since then simplified it, making the 3.0's addresses and communication protocol match the X7's.


### Detecting an EverDrive (PC side)
TODO


### Detecting a EverDrive (N64 side)
TODO


### Opening the EverDrive's USB interface (PC side)
TODO


### Uploading a ROM via USB
TODO


### N64->PC USB Communication
TODO


### PC->N64 USB Communication
TODO