This section describes how to add more flashcarts to UNFLoader and the USB library.

### PC Side
First, it is recommended that a new cpp source and header file be created which will house the functions relevant to your flashcart. To keep the code consistent, it is recommended to call it `device_FLASHCARTNAME.cpp` and `device_FLASHCARTNAME.h` (obviously replacing FLASHCARTNAME with an easily identifiable flashcart name). Then, it is recommended to have the following public functions:
```c
bool device_test_FLASHCARTNAME(ftdi_context_t* cart, int index); // Checks whether the connected flashcart is FLASHCARTNAME
void device_open_FLASHCARTNAME(ftdi_context_t* cart); // Opens the USB pipeline
void device_sendrom_FLASHCARTNAME(ftdi_context_t* cart, FILE *file, u32 size); // Sends the ROM to the flashcart
void device_senddata_FLASHCARTNAME(ftdi_context_t* cart, int datatype, char* data, u32 size); // Sends arbitrary data to the flashcart via USB
void device_close_FLASHCARTNAME(ftdi_context_t* cart); // Closes the USB pipeline
```
A shorthand name (`CART_FLASHCARTNAME`) should also be created and added as a `#define` to the list in `device.h`, with a number which is not in use by another cart, and your relevant header file should be added to the top of `device.cpp`.


When UNFLoader starts, it calls the function `device_find` (located in `device.cpp`) to check which flashcart is connected, by calling each cart's `device_test_FLASHCARTNAME` function. You can put your testing function inside the for loop where all the other carts are tested. It is recommended that your testing function not stall the program, because if your cart is very early on the list of carts that need to be tested, it will slow down the program for users who's carts are on the bottom. If the testing function suceeds, it should call a function that you create (preferrably named `device_set_FLASHCARTNAME`) which will store the saved flashcart and assign function pointers. This function should access the value of `cart->device_index`, which will store the `i` value of the for loop, and it should set `cart->carttype` to your cart's relevant `CART_FLASHCARTNAME` macro. The function pointers are as follows:
```c
void (*funcPointer_open)(ftdi_context_t*); // Should be device_open_FLASHCARTNAME
void (*funcPointer_sendrom)(ftdi_context_t*, FILE *file, u32 size); // Should be device_sendrom_FLASHCARTNAME
void (*funcPointer_senddata)(ftdi_context_t*, int datatype, char *data, u32 size); // Should be device_senddata_FLASHCARTNAME
void (*funcPointer_close)(ftdi_context_t*); // Should be device_close_FLASHCARTNAME
```
For a practical example, look at the `device_set_everdrive` function and how it is called in `device_find`. 

This is all that needs to be done, as now UNFLoader has enough information on how to call and use your functions. It is now up to you to actually implement the open, sendrom, senddata, and close functions. These functions headers should not be modified in any way, as they exist to abstract the connected flashcart to the end user.


### N64 Side
TODO