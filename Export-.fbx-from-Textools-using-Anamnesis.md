https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/ef673466-007f-473f-93c7-9320205ba3c9


# Prerequisites
In addition to having this plugin (FFXIV MMD Tools Helper) installed and running in Blender:
- [Anamnesis](https://github.com/imchillin/Anamnesis) must be installed and running
- [FFXIV TexTools](https://www.ffxiv-textools.net) must be installed and running
- FFXIV must be installed and running


# Steps
1. Export using Anamnesis export a .chara file (usually stored in your C:\Users\*username*\Documents\Anamnesis\Characters' folder)
2. Using FFXIV MMD Tools Helper in Blender, press the 'Read .chara file' button and open the .chara file you just created
3. It will read the .chara file and output the details in the System Console (to view it, go to Blender's "Window" -> "Toggle System Console")
4. Go to TexTools ("Options" -> "Customize") and copy/paste the color data from the Blender System Console into each box
5. Go to TexTools ("Options" -> "Customize") and set the "Default Race" as the race of your character in the .chara file
6. Now it's time to build your model in TexTools. Copy/Paste the model name from Blender System Console to the TexTools seach textbox and choose 'By Set'. A list of options (or just one if you're lucky) will show up. If your character's race is not selectable, choose the one that applies to your model as well as the closest associated race/gender (for example on most torsos, the female human torso is the same as the female miqote torso) and select 'Add to FMV'. Repeat this as many times as necessary until you have a FULL character model (hair/head/torso/legs/arms/tail/etc...). 
7. When you're sure that you've gotten everything for your character added to the FMV window, select 'Export'. Name the model whatever you want and press save. You're all done!

After you're finished with this, you can import your .fbx file into Blender using the steps in the [next guide](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Import-and-Animate-an-FFXIV-character).
