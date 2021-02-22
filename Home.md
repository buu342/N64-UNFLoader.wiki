### Welcome to the UNFLoader wiki

This wiki contains information relevant to developers wishing to extend the UNFLoader tool and/or libraries. 

These pages document useful information about the UNFLoader tool, the libraries, and the supported flashcarts. Explanations on how to extend the tool's functionalities are also provided.

For simplification of the documentation process, the pages were ordered in a specific way and it is recommended that you read the pages in the order they are numbered (as subsequent entries build on knowledge from the last ones). The chapters are short and will give you a very good overview of the program and libraries.

UNFLoader utilizes [the D2XX driver](https://www.ftdichip.com/Drivers/D2XX.htm) created by FTDI. A [programmers guide](https://www.ftdichip.com/Support/Documents/ProgramGuides/D2XX_Programmer's_Guide(FT_000071).pdf) is available if needed. If modifying the UNFLoader tool, it is recommended to become familiar with the FTD2XX library.

As a primarily libultra user, you might see me reference a few functions that you might not be familiar with if you use libdragon. Here's a handy dandy table to help you quickly convert between them:
| **libultra** | **libdragon** |
|--------------|---------------|
|`osPiReadIo`|`io_read`|
|`osPiWriteIo`|`io_write`|
|`osPiStartDma`|`dma_read` or `dma_write`, depending on whether `OS_READ` or `OS_WRITE` is used|
|`osWritebackDCache`|`data_cache_hit_writeback`|
|`osInvalDCache`|`data_cache_hit_invalidate`|
|`osWritebackDCacheAll`|`data_cache_hit_writeback_invalidate`|