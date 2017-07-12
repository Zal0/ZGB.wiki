It is very important that you understand the concept of banks. ZGB together with GBDK is taking most of the space in bank0 and gbt-player is using most of the space in bank1. That means you will have to put your code on bank 2 and further, and that you will have to use banks, whether you like it or not. Check the point 3 of my post [Game Boy Development Tips and Tricks (I)](http://zalods.blogspot.com.es/2016/07/game-boy-development-tips-and-tricks-i.html) for more info.

The good news is that you don't have to worry much about bank swapping since ZGB will take care of it in most situations (before calling start, update or destroy).

Bank management is managed in ZGB in 2 different ways
- **Setting the bank on the filename**: if you name your file [filename].[bank].c that will be compiled into the [bank] specified. All your maps, tiles and music should use this convention (eg: player.b3.c will be compiled into bank 3)
- **Setting the bank using #pragma bank [bank]**: this is the standard way sdcc handles banks. You should use this in all your code files. Also for States and Sprites you need to declare an extra var so the engine will know where it has been placed (And it will swap banks before calling start, update or destroy automatically). The first 3 lines of your States and Sprites should look like:
```
#pragma bank 2
#include "StateGame.h"
UINT8 bank_STATE_GAME = 2;
```
 having both declarations together will make things easier when moving parts of your code from one bank to another. 

As a suggestion start placing all your code files into bank 2 and all your resources into bank 3. When you run out of space you can increase the number of banks in the Makefile of your project (also remember the number of banks must be a power of 4: 4, 8, 16, 32...)
