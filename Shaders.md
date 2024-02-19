![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/3dbf771c-c03e-4186-a6bc-7ecd978779f0)


Sections:
- [Active Material](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#active-material)
- [Add Glossy Shader](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#apply-glossy-shader)
- [Add Eye Catchlight Shader](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#apply-eye-catchlight-shader)
- Apply Mektools Shader
    - [MekTools Skin Shader](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#apply-mektools-skin-shader)
    - [MekTools Eye Shader](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#apply-mektools-eye-shader)
- [Colorsetter Shaders](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#apply-colorsetter-shaders)
    - [Skin](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#skin)
    - [Eyes](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#eyes)
    - [Face](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#face)
    - [Face Accent](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#face-accent)
    - [Hair](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#hair)
    - [Hrothgar / Miqote Tail](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#hrothgar--miqote-tail)
- [Colorsetter Gear Texture Folder](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#colorsetter-gear-texture-folder)
- [Background Color](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#background-color)


------

### Active Material

Shortcut to selecting the active material for a mesh. 
![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/ea42a076-7b54-4a1d-9825-86335ec952fc)


------

### Apply Glossy Shader

Applies a 'Glossy BSDF' shader to a material. Once applied, the 'Roughness' skilder will be displayed, along with an 'X' button. The X button removes the shader from the active material


![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/2e497455-e761-484e-8c6f-dd023b8e012b)



#### Glossy Roughness Slider

Adjusts the Gossy shader's roughness


------

### Apply Eye Catchlight Shader

Adds a 'floating' eye catchlight to the currently selected mesh that:

- uses ffxiv's built-in "catchlight_1.png" texture
- moves/floats around the eye depending on your camera angle

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/31dc26d8-37c3-4970-9ae8-cf3956c20d2d)

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/870d519e-5157-4397-a7ea-d97e2efa48fa)


This works on its own, OR can be used in combination with the Mektools Eye Shader / Colorsetter Eye Shader.

------

### Apply MekTools Skin Shader

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/4aeb848a-75ee-4f62-b370-e0876a3c1060)

If you have the [MekTools Addon](https://www.xivmodarchive.com/modid/22780) installed, this will automatically apply the shader to the currently selected mesh, and add a few controls so that you don't need to go to the Shader Node Editor to adjust these settings. The X button removes the shader from the active material.

Upon applying this shader, a BACKUP of the original material is stored (it is the ORIGINAL name of the material prefixed with 'backup_'. This addon also adds a 'mektools_' prefix to the material as name as well. Pressing the 'X' button deletes the 'mektools_' material and restores the original 'backup_' to the active material for this mesh.

The following controls have been added (there's still more to add, like 'Lip Color' and 'Subsurface Color', but to be honest when I played with these settings, I didn't like the look, so it's not high on my priority list.

Anyway yeah embedded within the MekTools skin shader, the following controls has been exposed into this addon's panel:

- Subsurface Scattering
- Specular
- Wet
- Roughness

------

### Apply MekTools Eye Shader

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/ec9c8761-d369-4029-b637-a8d90e4f06d1)


If you have the [MekTools Addon](https://www.xivmodarchive.com/modid/22780) installed, this will automatically apply the eye shader to the currently selected mesh, and add a few controls so that you don't need to go to the Shader Node Editor to adjust these settings. The X button removes the shader from the active material.

Upon applying this shader, a BACKUP of the original material is stored (it is the ORIGINAL name of the material prefixed with 'backup_'. This addon also adds a 'mektools_' prefix to the material as name as well. Pressing the 'X' button deletes the 'mektools_' material and restores the original 'backup_' to the active material for this mesh.

- Eye Type (need to pick depending on the Character's Race/Tribe.
- Brightness
- Eye Color

Also allows user to select a different image diffuse file & catchlight image file. They're built into the MekTools addon, but you can change it if you want to.

------

### Apply Colorsetter Shaders

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/19f6e4e1-8fe9-4cd0-9698-3c31c1f66477)

Automatically adds the Colorsetter Shaders to the currently selected mesh, and add a few controls so that you don't need to go to the Shader Node Editor to adjust these settings. The X button removes the shader from the active material.

Upon applying this shader, a BACKUP of the original material is stored (it is the ORIGINAL name of the material prefixed with 'backup_'. This addon also adds a 'colorsetter_' prefix to the material as name as well. Pressing the 'X' button deletes the 'colorsetter_' material and restores the original 'backup_' to the active material for this mesh.

If [Apply .chara To Model](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#anamnesis-chara-file-apply-to-model) was used beforehand, it will automatically apply the .chara file's colors upon adding a Colorsetter Shader

Sample Video:

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/20f4480a-9aec-425b-bb94-0122e42475e5

Sections:
- [Skin](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#skin)
- [Eyes](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#eyes)
- [Face](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#face)
- [Face Accent](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#face-accent)
- [Hair](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#hair)
- [Hrothgar/Miqote Tail](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#hrothgar--miqote-tail)

------

#### Skin

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/32b0dc6e-4e5b-4232-9e3c-4e44eefc9210)

To be applied to any/all skin materials. You will know if this is the right material if the original material name contains a 'b' in between the race/gender ID 'c1101' and the material type ID '0001' such as 'c1101**b**0001'

The default skin textures are [included in this addon](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/ffxiv_mmd_tools_helper/assets/ffxiv_skin), and will be automatically applied to your FFXIV model. 

The skin type is detected depending on your race, tribe and gender. These details are from the [Face mesh upon .fbx import and storing the details it in the armature's custom properties data](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#import-ffxiv-fbx-file). 

**Properties:**
- **Skin Color**
- **Mix**: _For Hrothgar Only_. Determines how much of the fur pattern is visible.
- **Fur Pattern Color**: _For Hrothgar Only_.
- **Subsurface Scattering**
- **Specular Mix**
- **Diffuse _d texture**: Will automatically apply based on race/tribe/gender. NOTE: TexTools often exports the wrong Au Ra dark scales (Xaela I think?), you might need to replace the diffuse texture manually.
- **Multi _s texture**:
    - 'skin_m' for all races _except for Au Ra and Hrothgar_.
    - For Au Ra there are two different _s files, depending on your _Gender_. 'c1301b0001_s' for Male, 'c1401b0001_s' for Female. 
    - For Hrothgar there are 5 different _s files, each one depends on the fur pattern. Fur Pattern 'V1' texture is applied by default for Hrothgar, however if .chara file is applied beforehand, the correct fur pattern file will be applied.
- **Normal _n texture**: Will automatically apply based on race/tribe/gender.
- **Search/Replace Texture**:
  - If an image has _not been added yet_ , 'Search' will search for any files that match the _original material's name_ followed by either _d, _s, or _n. Not really needed here because this addon auto-applies the default/standard texture files.
  - If there is already an image attached, 'Replace' will search for any files in the specified folder with the _exact same filename as the currently attached image_ and will replace them. Useful for when looking to replace the default textures with _mods/upscaled_ textures.

------

#### Eyes

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/fd43b362-a2b5-40df-8ef7-8da156bc5f6d)

To be applied to the eyes material. You will know if this is the right material if the original material name ends in '_iri_a'

The default iris textures are [included in this addon](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/ffxiv_mmd_tools_helper/assets/ffxiv_iris), and will be automatically applied to your FFXIV model. 

The iris type is detected depending on your race and tribe. These details are from the [Face mesh upon .fbx import and storing the details it in the armature's custom properties data](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Shaders#import-ffxiv-fbx-file). 

**Properties:**
- **Eye Color**
- **Mix**: Determines how much of the odd eye color is applied to the _left eye_.
- **Odd Eye Color**
- **Specular Decay**
- **Multi iri_s texture**
- **Normal iri_n texture**
- **Search/Replace Texture**:
  - If an image has _not been added yet_ , 'Search' will search for any files that match the _original material's name_ followed by either _d, _s, or _n. Not really needed here because this addon auto-applies the default/standard texture files.
  - If there is already an image attached, 'Replace' will search for any files in the specified folder with the _exact same filename as the currently attached image_ and will replace them. Useful for when looking to replace the default textures with _mods/upscaled_ textures.

------

#### Face

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/d27aa7b2-cd69-43fe-bc5a-4c671e2d1391)

To be applied to the face material. You will know if this is the right material if the original material name ends in '_fac_a'

**Properties:**
- **Skin Color**
- **Subsurface Scattering**
- **Specular Mix**
- **Lip Color**
- **Diffuse fac_d texture**
- **Multi fac_s texture**
- **Normal fac_n texture**
- **Search/Replace Texture**:
  - If an image has _not been added yet_ , 'Search' will search for any files that match the _original material's name_ followed by either _fac_d, _fac_s, or _fac_n.
  - If there is already an image attached, 'Replace' will search for any files in the specified folder with the _exact same filename as the currently attached image_ and will replace them. Useful for when looking to replace the default textures with _mods/upscaled_ textures.

------

#### Face Accent

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/842ddc66-6a6d-4f26-90cc-2da01d86451c)

To be applied to eyebrows/limbal ring (Au Ra)/tattoo materials. You will know if this is the right material if the original material name ends in '_etc_a'

**Properties:**
- **Hair Color**: Eyebrow color
- **Mix**: ??? I forgot.
- **Tattoo Color**
- **Limbal Ring Color**
- **Limbal Mix**: How much of the limbal ring color is applied??? I forgot.
- **Limbal Intensity**: How much of an 'emissive' (glow in the dark) amount is applied
- **Multi etc_s texture**
- **Normal etc_n texture**
- **Search/Replace Texture**:
  - If an image has _not been added yet_ , 'Search' will search for any files that match the _original material's name_ followed by either _etc_s, or _etc_n.
  - If there is already an image attached, 'Replace' will search for any files in the specified folder with the _exact same filename as the currently attached image_ and will replace them. Useful for when looking to replace the default textures with _mods/upscaled_ textures.

------

#### Hair

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/abba6198-c377-48e8-b812-11a7d71cc8cb)

To be applied to hair materials. You will know if this is the right material if the original material name contains a 'h' in between the race/gender ID 'c1101' and the material type ID '0001' such as 'c1101**h**0001'

**Properties:**
- **Hair Color**
- **Mix**: How much of the hair highlights color is applied
- **Hair Highlights Color**
- **Anisotrophy**: ??? I dunno.
- **Multi hir_s texture**
- **Normal hir_n texture**
- **Search/Replace Texture**:
  - If an image has _not been added yet_ , 'Search' will search for any files that match the _original material's name_ followed by either _hir_s, or _hir_n.
  - If there is already an image attached, 'Replace' will search for any files in the specified folder with the _exact same filename as the currently attached image_ and will replace them. Useful for when looking to replace the default textures with _mods/upscaled_ textures.

------

#### Hrothgar / Miqote Tail

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/3222904a-fc19-48df-9712-2fe6b82b8609)

To be applied to **Hrothgar / Miqote Tails only**... **THERE IS NO SHADER FOR AU RA TAILS**. You will know if this is the right material if the original material name contains a 't' in between the race/gender ID 'c1101' and the material type ID '0001' such as 'c1101**t**0001'

**Properties:**
- **Hair Color**
- **Hair Highlights Color**
- **Highlights Mix**: How much of the hair highlights color is applied
- **Multi etc_s texture**
- **Normal etc_n texture**
- **Search/Replace Texture**:
  - If an image has _not been added yet_ , 'Search' will search for any files that match the _original material's name_ followed by either _etc_s, or _etc_n.
  - If there is already an image attached, 'Replace' will search for any files in the specified folder with the _exact same filename as the currently attached image_ and will replace them. Useful for when looking to replace the default textures with _mods/upscaled_ textures.

------

### Colorsetter Gear Texture Folder

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/f7b91332-6937-45cf-919a-3c3cf00a82e2)

Location of the FFXIV Gear's textures that you would like to apply the colorset addon's textures to. This should be set to your TexTools' gear's foldername that you have exported. Typically this would be found in the Documents\TexTools\Saved\*gear type* \ *gear name* folder

For example on my Windows 10 PC if I would like to apply the "Diados Jacket of Fending" textures, the folder where the textures are found would be: 
- C:\Users\ %userprofile%\OneDrive\Documents\TexTools\Saved\Body\Diadochos Jacket of Fending\
  or
- C:\Users\ %userprofile%\Documents\TexTools\Saved\Body\Diadochos Jacket of Fending\

Upon pressing the button to apply it, it will automatically apply the colorset addon's material to ALL meshes that share this material. The material will be prefixed with 'colorsetter_gear_' from it's original name. 

Unlike using the colorsetter addon on its own (that destroys the original material), THIS plugin will store a backup of the old material, it's original name will be prefixed with 'backup_'

In order for this to properly, you need:
1) The colorset addon installed in Blender([link](https://drive.google.com/drive/folders/10ashyJJ4HhJqFxDVnGU6s9lyJ0aFHRwa))
2) ALL the textures files that are available (diffuse, normal, specular, multimap, colorset, etc...) exported to JPG, BMP AND DDS from TexTools. Make sure Alpha textbox (A) is also checked before export as well. 
![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/20b3e6f7-3d72-423c-8a95-c108b33d92ad)

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/76c763c8-210c-4f4e-8ae6-d9a71cd5fca0

Please note: there is BUGS with the colorset addon that may prevent some DDS colorset files to be applied. This plugin (FFXIV MMD) will roll back any changes to prevent losing your original material. 
To see the actual error message, attempt to use the color setter plugin manually and review the Blender Console Window.

------

### Colorsetter Gear Settings

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/f196c7a0-8e35-44ba-8a5c-e9ce908a372e)

**Properties:**
- Multi _m/_d/_s: texture
- Normal _n texture
- Normal (Nearest) _n texture
- Diffuse _d texture
- Specular _s texture
- Specular Mask texture: ??? I have no idea what this does.
- Search/Replace Texture:
  - If an image has _not been added yet_ , 'Search' will search for any files that match the _original material's name_ followed by one of the suffixes in the above textures.
  - If there is already an image attached, 'Replace' will search for any files in the specified folder with the _exact same filename as the currently attached image_ and will replace them. Useful for when looking to replace the default textures with _mods/upscaled_ textures.

------

#### Background Color


![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/b85271e2-ef7e-4815-9478-8d489c5041d0)

Adds a background color that can be seen in renders. This is perfect for green screening/keying, as it is a uniform color and there is no gradient or shadows,  and it does NOT bleed any light/color onto your scene. Pressing the 'X' button will remove the shaders.

