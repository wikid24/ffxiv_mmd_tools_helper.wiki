So you [imported and rigged your FFXIV character successfully](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Import-and-Animate-an-FFXIV-character), but the textures are all weird or flat or black, or doesn't match how the textures look in-game? 

When you [export a .fbx file from Textools](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Export-.fbx-from-Textools-using-Anamnesis), it actually replaces all of an FFXIV's raw textures with it's own color 'approximations' of what the shaders look like in-game with it's own flat, boring textures. 

The Colorsetter addon fixes these boring textures by replicating the same look as in-game-- it simulates the shiny, metallic, glowing, wet, bumpy, or color-popping textures from your gear, as well as the skin/hair/face/tattoo colors for the rest of the body. 

To do that it needs to replace the default flat textures that came with the .fbx file with the _original raw, unedited textures_, then apply the Colorsetter addon's special shaders to it.

This FFXIV MMD Tools Helper addon is mostly a wrapper _on top of_ the Colorsetter addon to make it _much simpler_ to use.

# Prerequisites
In addition to having this plugin (FFXIV MMD Tools Helper) installed and running in Blender, you also need:
- [Anamnesis](https://github.com/imchillin/Anamnesis) installed and running
- [FFXIV TexTools](https://www.ffxiv-textools.net) installed and running
- [Colorsetter Addon](https://drive.google.com/drive/folders/10ashyJJ4HhJqFxDVnGU6s9lyJ0aFHRwa) must be installed in Blender

# Part 1 - Extracting the raw (unmodified) textures from TexTools

To use Colorsetter Addon we need the original, raw unedited image files for the body part or equipment/accesstory you'd like to apply it to (we get those from exporting them directly from TexTools). 

First things first-- do you want to apply the colorsetter shader addon to Gear/Accessories ? Or to Body parts?

## Export textures for gear:

1) Using the .chara file you got from [export a .fbx file from Textools](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Export-.fbx-from-Textools-using-Anamnesis), follow steps 1-3 to read the .chara file data. 

2) Once you've identified the equipment piece, go to 'Textures' tab and export every single texture that is listed

## Export textures for body parts:

1) Using the .chara file you got from [export a .fbx file from Textools](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Export-.fbx-from-Textools-using-Anamnesis), follow steps 1-3 to read the .chara file data.

2) Once you've identified the equipment piece, go to 'Textures' tab and export every single texture that is listed



# Part 2 - Applying the Colorset shaders to Gear

TBD

# Part 3 - Applying the Colorset shaders to Skin/Clothes

TBD

# Part 1 - Applying Shaders to Gear / Clothing

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/0159a68a-b682-49dc-a768-3122d81ae479

# Part 2 - Applying Shaders to 

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/8ca124b8-1440-4111-9ad9-c1f30b9976ae

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/89576976-a454-4998-b41b-07c9683937eb




# Steps
- TBD