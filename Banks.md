It is very important that you understand the concept of banks. Check the point 3 of my post [Game Boy Development Tips and Tricks (I)](http://zalods.blogspot.com.es/2016/07/game-boy-development-tips-and-tricks-i.html) for more info.

The good news is that you don't have to worry much about bank swapping since ZGB will take care of it in most situations (before calling start, update or destroy).

ZGB used bankpack from GBDK-2020 so you don't need to worry about where to place your code or resources. Just make sure that:
- **_#include "Banks/SetAutoBank.h"_** is added at the beggining of your States and Sprites
- If you need to call an sprite function from another sprite make sure that you addd the work **BANKED** at the end of its declaration
```C
void HitMe();        //WRONG!!
void HitMe() BANKED; //RIGHT!
```
- Check the png created in the Debug/Release folder to get an overview of your banks usage. For a more detailed information you can use [RomUsage](https://github.com/bbbbbr/romusage)
- Increase N_BANKS (must be a power of two: 2, 4, 8, 16...) in your makefile If you run out of rom space. You will receive a message like this
```
2>EXEC : error : size of the buffer is too small.
```