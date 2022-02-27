This section describes how to add more flashcarts to UNFLoader and the USB library.

### PC Side
First, it is recommended that a new cpp source and header file be created which will house the functions relevant to your flashcart. To keep the code consistent, it is recommended to call it `device_FLASHCARTNAME.cpp` and `device_FLASHCARTNAME.h` (obviously replacing FLASHCARTNAME with an easily identifiable flashcart name). Then, it is recommended to have the following public functions:
```c
bool device_test_FLASHCARTNAME(ftdi_context_t* cart, int index); // Checks whether the connected flashcart is FLASHCARTNAME
void device_open_FLASHCARTNAME(ftdi_context_t* cart); // Opens the USB pipeline
void device_sendrom_FLASHCARTNAME(ftdi_context_t* cart, FILE *file, u32 size); // Sends the ROM to the flashcart
bool device_testdebug_FLASHCARTNAME(ftdi_context_t* cart); // Checks whether debug mode can be used with this flashcart
void device_senddata_FLASHCARTNAME(ftdi_context_t* cart, int datatype, char* data, u32 size); // Sends arbitrary data to the flashcart via USB
void device_close_FLASHCARTNAME(ftdi_context_t* cart); // Closes the USB pipeline
```
A shorthand name (`CART_FLASHCARTNAME`) should also be created and added as a `#define` to the list in `device.h`, with a number which is not in use by another cart, and your relevant header file should be added to the top of `device.cpp`.


When UNFLoader starts, it calls the function `device_find` (located in `device.cpp`) to check which flashcart is connected, by calling each cart's `device_test_FLASHCARTNAME` function. You can put your testing function inside the for loop where all the other carts are tested. It is recommended that your testing function not stall the program, because if your cart is very early on the list of carts that need to be tested, it will slow down the program for users who's carts are on the bottom. If the testing function suceeds, it should call a function that you create (preferrably named `device_set_FLASHCARTNAME`) which will store the saved flashcart and assign function pointers. This function should access the value of `cart->device_index`, which will store the `i` value of the for loop, and it should set `cart->carttype` to your cart's relevant `CART_FLASHCARTNAME` macro. The function pointers are as follows:
```c
void (*funcPointer_open)(ftdi_context_t*); // Should be device_open_FLASHCARTNAME
void (*funcPointer_sendrom)(ftdi_context_t*, FILE *file, u32 size); // Should be device_sendrom_FLASHCARTNAME
bool (*funcPointer_testdebug)(ftdi_context_t*); // Should be device_testdebug_FLASHCARTNAME
void (*funcPointer_senddata)(ftdi_context_t*, int datatype, char *data, u32 size); // Should be device_senddata_FLASHCARTNAME
void (*funcPointer_close)(ftdi_context_t*); // Should be device_close_FLASHCARTNAME
```
For a practical example, look at the `device_set_everdrive` function and how it is called in `device_find`. 

This is all that needs to be done, as now UNFLoader has enough information on how to call and use your functions. It is now up to you to actually implement the open, sendrom, senddata, and close functions. These functions headers should not be modified in any way, as they exist to abstract the connected flashcart to the end user.

If you choose to implement `FLASHCARTNAME_senddata` support for your device, it is recommended that you have read the both [Section 1](1%29-How-UNFLoader-works) and [Section 2](2%29-How-the-USB-Library-works) of this wiki to fully understand the communication protocol.

### N64 Side
First, open `usb.h` and add a relevant `CART_FLASHCARTNAME` macro using `#define` that references your cart. Much like on the PC side, the N64 USB library has a function called `usb_findcart` where each known cart type is tested individually, and if it passes, a global variable (`usb_cart`) gets assigned the `CART_FLASHCARTNAME` value. But due to how the library is written, the function pointers aren't assigned here and are instead in a switch statement in `usb_initialize` which use the value of the `usb_cart` variable to assign the pointers. The functions which you should create, relevant to your flashcart are:
```c
void usb_FLASHCARTNAME_write(int datatype, const void* data, int size); // Sends data to USB with the specific datatype and size
u32  usb_FLASHCARTNAME_poll(); // Checks if there is incoming USB data, and places it in ROM space 
void usb_FLASHCARTNAME_read(); // Reads 512 bytes of the USB data in ROM (offset by the value of the global variable usb_readblock) and places it in the global variable usb_buffer.
```

These functions should be assigned to the following function pointers:
```c
void (*funcPointer_write)(int datatype, const void* data, int size);
u32  (*funcPointer_poll)();
void (*funcPointer_read)();
```

As usual, it is up to you to implement the functions as you see fit, and you are free to make as many helper functions as you want, so long as the original function arguments remain unchanged. It is recommended that you have read the both [Section 1](1%29-How-UNFLoader-works) and [Section 2](2%29-How-the-USB-Library-works) of this wiki to fully understand the communication protocol. You can use the `USBHEADER_CREATE` macro to assist you in creating the data header, and the `USBHEADER_GETTYPE` and `USBHEADER_GETSIZE` to deconstruct it. You should ensure that, when reading from USB, that the `usb_datatype` and `usb_datasize` global variables are properly set, that `usb_dataleft` is given the same value as `usb_datasize`, and that `usb_readblock` is reset to `-1`. For a practical example, check out how the EverDrive is implemented in the USB library.

It is also up to you to ensure that the library is compatible with both libdragon and libultra. You should use `#if USE_OSRAW` to separate your code to work with either the `osPi` or `osPiRaw` functions of libultra, and `#ifdef LIBDRAGON` to separate your libdragon code from the libultra code.