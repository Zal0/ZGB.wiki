Some guidelines you must follow to make your life easier when developing for Game Boy using ZGB:

- **Tiles**:
	- Place them in the **res/** folder of the root directory of your project
	- In the Export To... set te filename as src/[tile name].[bank].c
	- When making changes besides saving your file remember to Export it 
- **Maps**:
	- Place them in the **res/** folder of the root directory of your project
	- When setting the tileset of a map (File->Map Properties) ensure the Filename is relative (it shouldn't contain any folders on the path, eg: "C:\Users\Zalo\ZGB-template\res\tiles.gbr" should be changed to just "tiles.gbr"). This will make your life easier if you are working on your game with more people
	- In the Export To... set te filename as src/[map name].[bank].c
	- In the Export To... ensure you have the Location Format like this
	![enter image description here](https://raw.githubusercontent.com/Zal0/ZGB/master/doc%20files/4-Location%20Format.PNG)
	- When making changes besides saving your file remember to Export it 
- Music:
	- Place your music mod files in the res/music folder
	- The makefile will handle the conversion automatically so you don't need to worry about it
	- For more info about music formats check the [gbt-player](https://github.com/AntonioND/gbt-player) docs
