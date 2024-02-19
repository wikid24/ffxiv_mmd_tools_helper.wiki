## Bones and IK
![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/1fcd5396-ca1b-40bd-9056-7a144297acf3)

Sections:
- [Visibility Shortcuts](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#visibility-shortcuts)
- [MMD Conversion Dropdown List](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#mmd-conversion-dropdown-list)
- [Find & Replace](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#find--replace)
- [Bone Groups](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#bone-groups)

------

### Visibility Shortcuts

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/3874acc0-c1c1-4813-80ff-e9afa8e057e2)

Shortcuts to the standard visibility options found on **Armature** -> **Viewport Display** panel:

- Hide/Show bones
- Hide/Show bone names
- Show bones in front of all other objects
- Display bones as:
    - Octahedral
    - Stick
    - Envelope
    - B-Bone
    - Wire
- Hide/Show armature (shortcut to the **MMD Tools** hide/show armature button, only displayed if model has been [converted to MMD Model](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#initialize-mmd-struture) format):

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/36507716-0f5b-4bad-b976-b4af4d34a73e)

------

### MMD Conversion Dropdown List

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/5262e25b-e78d-4b2d-be02-31f7f054699c)


Various steps to add/remove certain bones to MMD Format. _NOTE: Bones must be renamed from ['FFXIV' to 'MMD English' format](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#mass-rename-bones) for most of these to work._

#### Run Steps 1 to 12

Shortcut to running steps 1 to 12 in order

#### 1  -  Remove unused bones (no vertex groups)

Shortcut to [flag 'unused' bones](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#flag-unused-bones-as-unused) and [delete 'unused' bones](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#delete-unused-bones). 
Removes any bones without any meshes attached. Useful since the standard FFXIV bone struture that is imported includes bones including ones with no meshes attached. Removing them makes the armature cleaner / easier to see in Blender

#### 2  -  Correct MMD Root and Center bones

Adds the MMD 'root' and 'center' bones if they don't already exist on the model, and move the bones to the correct position while at rest pose

#### 3  -  Correct MMD Groove bone

Adds the MMD 'groove' bone if they don't already exist on the model, and move the bones to the correct position while at rest pose

#### 4  -  Correct MMD Waist bone

Moves the 'waist' bone to the correct position while at rest pose

#### 5  -  Correct Waist Cancel L/R bones

Adds the _special_ MMD 'waist_cancel_l' and 'waist_cancel_r' bones to the correct position, and sets the legs as their parent bones. These are modifiers that prevent the rest of the armature moving from the waist down. Useful for some certain MMD Models. Sometimes it's needed for VMD files, some times it is not. If there are issues with these bones, refer to the FAQ [question](https://github.com/wikid24/ffxiv_mmd_tools_helper#q-why-are-the-leg-meshes-not-following-the-leg-bones-what-kind-of-witchcraft-is-this)  to fix

#### 6  -  Correct MMD 'view cnt' bone

Adds 'view_cnt' bone. Not really needed in Blender, but it's a placeholder bone useful sometimes for animating stuff in Miku Miku Dance, as some properties are keyframed to this bone.

#### 7  -  Correct Shoulder/Arm/Elbow Bone Lengths

Adjusts the standard FFXIV Bone lengths and positions to be closer to a standard MMD model. THIS IS NOT PERFECT, but it definitely helps. I still haven't figured out the exact position in order to get VMD files to animate the arms 100%. If there are issues upon importing a VMD file, refer to this [FAQ question](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master#q-when-i-play-an-animation-the-arms-dont-line-up-exactly-to-the-animation-or-clipcollide-into-the-headbodyother-hand-at-certain-parts-how-do-i-fix-this).

#### 8  -  Add Eyes Control Bone

Adds the special MMD 'Eyes' controller bone that is used to control 'eye_L' and 'eye_r' at the same time. Applies rotation to both bones

#### 9  -  Add Arm Twist Bones

Adds the special MMD 'arm_twist_1','arm_twist_2','arm_twist_3', 'wrist_twist_1', 'wrist_twist_2', 'wrist_twist_3' twist bones, for additional arm fine-tuneing for animations. Needed for some VMD animation files. 

#### 10 -  Add Shoulder Control Bones

Adds the special MMD 'should_C','shoulder_P' bones. Needed for some VMD animation files. 

#### 11 -  Add Leg/Foot IK
Adds the _standard_ MMD Leg/Foot IK Bones:
- leg IK_root_L
- leg IK_root_R
- leg IK_L
- leg IK_R
- toe IK_L
- toe IK_R

And also adds the _special_ MMD Control bones (used to move the meshes in certain direction _after_ IK is applied, since once IK is applied, you can no longer directly move the pose bone like you would with a non-IK bone):
- leg_L_D
- leg_R_D
- knee_L_D
- knee_R_D
- ankle_L_D
- ankle_R_D
- toe_L_EX
- toe_R_EX
- knee_2_L_D
- knee_2_R_D

#### 12 -  Auto-Fix MMD Japanese/English Bone Names

Shortcut to the [button with the same name](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#auto-fix-mmd-japanese--english-bone-names) in 'Export MMD Preparation' panel

#### 13 -  Add Hand/Arm IK

Adds some IK to hands/arms, similar to Leg/IK. Unlike Leg/Arm IK, this one is rarely if ever used in a VMD motion file, and is recommended that you don't use it unless it is actually called for. 

#### 14 - Add Extra Finger Bones (select finger mesh first)

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/7977812b-5c03-40fa-a3bb-6d30b22adfcd)


Adds a third finger bone (the last bone tip of a finger) to FFXIV models, since they only have 2 finger bones. Script will attempt to automatically weight paint the bones, but it is hit or miss. I'd avoid doing this unless you like weight painting manually. Ensure that the hand mesh is selected first _before_ running this command.

#### 15 - Add Extra Breast Tip Bones

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/4289c853-e186-4a68-9695-5dd7d336f230)


Will add an extra bone tip to the breasts bones (j_mune_l, j_mune_r) to match some other similar looking MMD Models, though it is not needed in Blender. Only useful if you're planning to [export to PMX format](https://github.com/wikid24/ffxiv_mmd_tools_helper#q-i-want-to-export-my-model-to-pmx-format-how-do-i-do-that) and continue rigging using PMX Editor.

#### 16 - Merge Double-Jointed Knee (FFXIV PMX Export Only)

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/5a10f28c-39c6-443c-8ab8-bc2bb21f2af0)


Since most standard MMD Models don't have these 'double-jointed' knees, this will merge the FFXIV- 'j_asi_c_l' and 'j_asi_b_l'(or Knee_L if you've renamed the bone) bones into one, and attempt merging the weight painting into the newly merged bone.  Only useful if you're planning to [export to PMX format](https://github.com/wikid24/ffxiv_mmd_tools_helper#q-i-want-to-export-my-model-to-pmx-format-how-do-i-do-that) and continue rigging using PMX Editor, otherwise if you're planning on staying in Blender, stick with the double-jointed knee to avoid extra headache.

#### EXPERIMENTAL - Adjust Arm Position for FFXIV Models

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/5f07fd05-b342-419f-81fd-4aa3ace99dad)

In the case of issues with the [arms not moving properly or going through the body/face using VMD animation files](https://github.com/wikid24/ffxiv_mmd_tools_helper#q-when-i-play-an-animation-the-arms-dont-line-up-exactly-to-the-animation-or-clipcollide-into-the-headbodyother-hand-at-certain-parts-how-do-i-fix-this),  this attempts to adjust the should/arm/elbow bone postitions further to align with a stanard MMD Model. Sometimes it works and solves all the related arm motion problems, sometimes it doesn't. I can't seem to find a proper solution that will 100% work 100% of the time :S

#### Convert FFXIV Boobs to Genshin Boobs

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/c09f9db1-ef4f-417e-925c-9725c8d93519)

Leverages the bone structure for boobs found on Genshin Impact models and applies the same 'style' to FFXIV boobs:

- j_mune_l/r renamed to j_mune_l/r_mid
- mid bone is rotated 90 degrees and pointed downwards towards
- new j_mune_l/r_top (parent bone to j_mune_l/r_mid)
- new j_mune_l/r_bot
- new j_mune_core (parent bone to the _top and _bot bones)

When combined with [converting this to an MMD Model](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#initialize-mmd-struture) and applying [Rigid Bodies from FFXIV Template](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#from-ffxiv-template) + [Joints from FFXIV Template](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#joints), give the boobs a better looking bounce effect using MMD physics.

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/f2aa4972-e705-4df5-858f-28f2be539918


------

### Find & Replace

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/3f2b77ad-7c98-4b20-b205-e89344daa5cd)


#### Find 
Will search for any bone of the selected armature (in edit mode or pose mode) containing the search text provided

#### Replace
Combined with the find textbox, will rename any found bones to the new name provided

#### Selected only checkbox
Will limit the 'replace' to only _selected_ bones

------

### Bone Groups

#### Auto Generate
Will add the armature's bones to the Blender's **Armature -> Bone Groups** panel, according to the [metadata bone group dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv). If bone name is found matched in the 'mmd_english',	'mmd_japanese',	'mmd_japaneseLR', 'blender_rigify', or 'ffxiv' columns, will add the bone to the bone group specified in the 'blender_bone_group' column

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/c07eeed1-8a29-41e8-a027-8faf496404ba)
