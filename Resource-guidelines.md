Some guidelines you must follow to make your life easier when developing for Game Boy using ZGB:

- **Tiles**:
	- Place them in the **res/** folder of the root directory of your project
	- Do not export or change the export settings, ZGB tools will manage that for you
- **Sprites**:
	- Place them in the **res/sprites** folder of the root directory of your project
	- A meta file will be created the firs time you compile them. You need to adjust the width and heihgt and the rectangle collision
- **Maps**:
	- Place them in the **res/** folder of the root directory of your project
	- When setting the tileset of a map (File->Map Properties) ensure the Filename is relative (it shouldn't contain any folders on the path, eg: "C:\Users\Zalo\ZGB-template\res\tiles.gbr" should be changed to just "tiles.gbr"). This will make your life easier if you are working on your game with more people
	- Do not export or change the export settings, ZGB tools will manage that for you
- Music:
	- Place your music mod files in the res/music folder
	- The makefile will handle the conversion automatically so you don't need to worry about it
	- For more info about music formats check the [gbt-player](https://github.com/AntonioND/gbt-player) docs
