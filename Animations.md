Let's make our Sprite animate when walking

 - Open the file **player.bgr** with **Game Boy Tile Designer** (you should associate the extension *.gbr to be always opened whit this program if you haven't done it yet)
 - Change the aspect of the Sprite by a boy and add a couple of frames for the walking animation. Something like this 
![enter image description here](https://raw.githubusercontent.com/Zal0/ZGB/master/doc%20files/2-anim.PNG)
 - Now go to File->Export To... and Update the **number of frames** (From 0 to 2) and after that Save your file
 - If you Build your the project now you should see the new Sprite instead of the Game Boy
 - In **ZGBMain_Init.c** we need to update the number of frames of our sprite, the last parameter of **INIT_SPRITE** does exactly that: 
```
INIT_SPRITE(SPRITE_PLAYER, player, 3, FRAME_16x16, 3);
```
 - Animations are declared as arrays of UINT8, the first value is the number of frames. Declare the next arrays on **SpritePlayer.c**
```
const UINT8 anim_idle[] = {1, 0};
const UINT8 anim_walk[] = {2, 1, 2};
```
 - And now you can animate your character like this:
```
void Update_SPRITE_PLAYER() {
	if(KEY_PRESSED(J_UP)) {
		THIS->y --;
		SetSpriteAnim(THIS, anim_walk, 15);
	} 
	if(KEY_PRESSED(J_DOWN)) {
		THIS->y ++;
		SetSpriteAnim(THIS, anim_walk, 15);
	}
	if(KEY_PRESSED(J_LEFT)) {
		THIS->x --;
		SetSpriteAnim(THIS, anim_walk, 15);
	}
	if(KEY_PRESSED(J_RIGHT)) {
		THIS->x ++;
		SetSpriteAnim(THIS, anim_walk, 15);
	}
	if(keys == 0) {
		SetSpriteAnim(THIS, anim_idle, 15);
	}
}
```