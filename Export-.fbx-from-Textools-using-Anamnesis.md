https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/ef673466-007f-473f-93c7-9320205ba3c9


# Prerequisites
In addition to having this plugin (FFXIV MMD Tools Helper) installed and running in Blender, you need:
- [Anamnesis](https://github.com/imchillin/Anamnesis) must be installed and running
- [FFXIV TexTools](https://www.ffxiv-textools.net) must be installed and running
- FFXIV must be installed and running


# Steps
1. In Anamnesis, export a .chara file by going to 'Export' -> 'Save with Metadata' (usually stored in your `C:\Users\*username*\Documents\Anamnesis\Characters` folder)
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/37b5e074-0ff0-40c8-830b-32c008cc51ad)

2. In Blender using FFXIV MMD Helper addon, press the 'Read .chara file' button and open the .chara file you just created

    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/056e60e1-efee-41bf-a669-9406e3ede3dc)

3. It will read the .chara file and output the details in the System Console (to view it, go to Blender's "Window" -> "Toggle System Console")
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/1663c22d-6967-4f13-a085-b8b1303bef60)

4. Go to TexTools ("Options" -> "Customize") and copy/paste the color data from the Blender System Console into each box
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/1e8c7f74-115e-49cc-acd0-8dada01e6bd5)


5. If your character is Au Ra or Hyur Highlander, set the tribe for your Skin Race, otherwise leave it on Hyur Midlander. Also set the Default Race.
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/3076c8cb-2be5-4263-b811-f2f454d306a3)

6. Now it's time to build your model in TexTools. Copy/Paste the model name from Blender System Console to the TexTools seach textbox and choose 'By Set'. A list of models matching that text you just pasted in will show up. Pick 'Add to FMV' to add this body part/equipment/accessory to the FMV window.

    For face/hair/tail there should only be one option selected:
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/8451d35c-2af3-48f8-bd2c-af1847c51712)

    For equipment and accessories, it's almost the same as above but there is more steps involved as you need to pick the model that is designed for your character's **race/gender**:
    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/4eff0c9d-17d6-4911-a4a4-e5745319f562)

    If your character's race/gender is not directly selectable, choose one that is the **closest associated race/gender** (for example on most torsos, the female human torso is the same as the female miqote/au-ra torso since they all use the same model) and select 'Add to FMV'. Repeat this as many times as necessary until you have a FULL character model (hair/head/torso/legs/arms/tail/etc...). 

7. When you're sure that you've gotten everything for your character added to the FMV window, select 'Export'. Name the model whatever you want and press save. You're all done!

    ![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/6f7dad0f-099d-4206-98ff-9f8d9e1678bd)

    By default, .fbx file will be saved in your stored in your `C:\Users\*username*\Documents\TexTools\Saved\FullModel\*whatever_you_called_it*` folder


    After you're finished with this, you can import your .fbx file into Blender using the steps in the [next guide](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Import-and-Animate-an-FFXIV-character).
