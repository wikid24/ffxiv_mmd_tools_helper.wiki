https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/8ca124b8-1440-4111-9ad9-c1f30b9976ae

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

# Part 1 - Extracting Textures for Body/Hair/Skin/Face/etc.

To use Colorsetter Addon we need the original, raw unedited image files for the body part or equipment/accesstory you'd like to apply it to (we get those from exporting them directly from TexTools). 

1) In Blender viewport, select the body part you'd like to apply the colorsetter shader to. On the 'Shader' panel you should see the 'Material:' section show the name of the material attached to the model. 

    In this example it is called `mt_c1401b0001_a.001`:
    - c1401b0001 <-- `Model Name`
    - a <-- `Material Type`

    We _need_ this info to find the texture in TexTools

    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/c79038a7-0619-423c-9fac-d362a48f08b8)

2) In TexTools copy/paste the `Model Name` into the search bar, and set it to By Set. One model should show up. Select it. Then select the `Material Type` from the dropdown list.
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/030ff78e-9788-4f21-bce7-4f81f0b3cb22)

3) Select 'A' to ensure alpha channel is exported, then click 'Export .PNG/.DDS/.BMP'. Texture Files should be saved in `C:\Users\*yourusername*\Documents\TexTools\Saved` by default
    
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/96b28296-d3c7-45f5-8118-066b8a48b513)

4) Repeat step 3 for every single texture map that is displayed on the dropdown

    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/96e94cab-985f-48fb-a0ec-1e23283571b1)


    Congrats you have all the textures needed to apply the Colorsetter shaders for this body part! On to part 2...

# Part 2 - Apply Colorsetter Shader for Body/Hair/Skin/Face/etc.

Continuing on from Part 1, since we have the texture exported, we can apply the Colorsetter Shaders for skin.

1) By simply looking at the selected object it's a skin-type material, we're going to apply Colorsetter's skin preset:

    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/b03ed27e-6209-4c00-adae-6d60902439e8)

2) This addon will attempt to find the skin type and apply it. You'll know if it found the files successfully if you actually has some texture files applied in these textboxes. If it didn't, we move on to next step.

    
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/a6fe377f-9a05-4b2e-b296-435b22041532)


3) (only needed if step 2 did not automatically apply the texture files) To find the texture files, navigate to where your textures are stored and press the search icon
 
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/c2926a7e-1f5a-40ed-9a73-729851999d22)

4) Now that we actually have the shaders applied in Blender, we can leverage the Anamnesis .chara file to apply the color settings to the shaders so that they actually use the same colors as in-game. With your character's aramature (bones) selected, In the 'Import FFXIV Model' section, select `Apply to Model`, and pick any .chara file.

   
   ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/bb613a7a-9cd1-4926-8ecf-d2a8fdf6cfe1)

    It will apply the colors and settings automatically. BOOM. Done.

    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/fda82574-a809-457f-a23e-6d17713933b5)


# Example Applying shaders to every body part


https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/89576976-a454-4998-b41b-07c9683937eb
   

    

# Part 1 - Extracting the raw (unmodified) textures from TexTools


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



# Part 2 - Applying Shaders to 




https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/0159a68a-b682-49dc-a768-3122d81ae479
https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/0159a68a-b682-49dc-a768-3122d81ae479

# Steps
- TBD