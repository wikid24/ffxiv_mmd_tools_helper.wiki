![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/f29190a3-d4c0-4f08-9469-fc512f344828)

Sections:
- [Dropdown List](#dropdown-list)
- [Bust Slider](#bust-slider)
- [Rigify Meta-Rig](#rigify-meta-rig)
- [MekTools Rig](#mektools-rig)
- [Bone Compare](#bone-compare)
- [VMD Inspector](#vmd-inspector)

------

### Dropdown List

#### Fix object axis (90 degrees)

Rotates an object's axis by (you guessed it) 90 degrees, and then does a 'Apply All Transformations' so that this becomes the new XYZ 0,0,0

#### Combine 2 bones

Attempted to merge two bones into one one, as well as attempts to merge the weight painting from the two bones together, but the weight painting might not be perfect and will probably still need to be fixed for any/all bones that used to leverage it.

#### Flag Unused bones as 'unused'

Scans the armature for any bones that are not used by any meshes, and adds a prefix of 'unused_' to them. Please note: any bones that are identified as 'is_special' bones on the [metadata bone dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv) are excluded from this

#### Delete 'unused' bones

Combined the the setting above, it does exactly that.

#### Remove Orphaned Rigid Bodies

Scans the armature for any rigid bodies that exist but it cannot find it's associated bone. This will delete these rigid bodies. 
Used for making sure MMD Tools doesn't crash or act weird when physics is turned on. Sometimes you delete a bone, and this happens.

#### Remove Orphaned Joints

Scans the armature for any joints that exist but it cannot find either of the two rigid bodies that it is supposed to be attached to. This will delete these joints. 
Used for making sure MMD Tools doesn't crash or act weird when physics is turned on. Sometimes you delete a rigid body, and this happens. I delete rigid bodies a lot, and this has been extremely useful to me.

#### Reset Selected Edit Bone Postions

Resets the bone's position to the _original_ edit bone position that was captured upon [.fbx Import](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Import-FFXIV-Model#import-ffxiv-fbx-file) in the _local_ space

------

### Bust Slider

Adjusts the boobie size of pose bones 'j_mune_l' and 'j_mune_r', and adds a keyframe to frame 0 so that it (hopefully) stays that size when you import a VMD motion file. I don't know why sometimes it works, and sometimes it doesn't... If anyone wants to do some boobie research and let me know what's up, I'll try to fix it.

The scale slider should match the same settings as the FFXIV game ([reference data link](https://docs.google.com/spreadsheets/d/1kIKvVsW3fOnVeTi9iZlBDqJo6GWVn6K6BCUIRldEjhw/edit#gid=296196266)).

Here's the boobie math:
- scale_x = 0.92 + (bust_scale_number * 0.16)
- scale_y = 0.816 + (bust_scale_number * 0.368)
- scale_z = 0.8 + (bust_scale_number * 0.4)


------

### Rigify Meta-Rig

Allows you to add a pre-rigged [Rigify Meta-Rig](https://docs.blender.org/manual/en/latest/addons/rigging/rigify/metarigs.html) to your FFXIV Model. To use, you must have the [Rigify Addon installed](https://www.pluralsight.com/blog/tutorials/rigging-minutes-blenders-rigify-addon) (it's in the Blender Addon Menu but it's disabled by default. These features currently in 'research' phase, so don't expect everything to work properly.

#### Add

Shortcut to adding a "Human (Meta-Rig)" from the standard menu

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/7ef977c4-c23f-421c-a697-3c718a1df56e)

#### Fix

Will adjust the Meta-Rig's bone structure to match that of your MMD Model. Leverages the [metadata dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv) to match any MMD English, MMD Japanese, MMD Japanese.LR or FFXIV bone against it's corresponding Rigify Meta-Rig bone name. Only the body has been mapped, the face will take a lot longer to figure out.

#### Apply

Shortcut to pressing the 'Generate Rig' button in Rigify Addon.

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/6841c5e3-25db-4fc5-8546-f2c17629fb43)


Note: To make everything work 'properly', I will probably need to enable/disable a bunch of stuff in the 'Advanced' section of Rigify, but again for now it's on the backburner.



------ 

### MekTools Rig

#### Add MekTools Rig

If you have the [MekTools Addon](https://www.xivmodarchive.com/modid/22780) installed, will automatically add the MekTools rig to your selected FFXIV Model.

Tool automatically detects your character's race, tribe and gender so all you gotta do is press the button and it will automatically add the rig, as well as apply the 'armatuer deform' modifier to the MekTools rig for ALL your meshes. That's one less step for you and a lot of less rigging work

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/fba6cce1-cbce-4d94-bf79-10690a0bcd9b)

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/5cd79810-a665-4fdb-843c-d85b45dd437d)


------ 

### Bone Compare

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/05559671-8d9a-4f27-ae9a-e653a3000e42)

#### Source

Selects the source armature from which to find & compare a source bone

#### Target

Selects the target armature from which to select a target bone

#### Swap Source & Target Armature

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/20f5d469-d760-4cde-9ea0-281b6d72d977)


Swaps the source armature & target armature. Upon pressing it, if there is a matching source armature bone from whatever is filled out on the bone textbox, it will auto-fill the 'Bone' field with the source armature's bone. Leverages the [metadata dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv) to match any MMD English, MMD Japanese, MMD Japanese.LR, FFXIV, or Rigify Meta-Rig bone.

#### Select the current active bone as the target bone

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/6b246eb0-d22b-469f-ac88-c16cea92eb17)

Sets the currently selected active bone in the viewport as your target bone.


#### Copy Rotation - Source Bone

Applies a 'Copy Rotation' modifier from the source bone (if there indeed is a match) to the selected target bone in the textbox. 

#### Copy Rotation - All Arm Bones

Applies a 'Copy Rotation' modifier to the following MMD English-equivalent bones on the target armature:

- arm_L/R
- elbow_L/R
- wrist_L/R
- thumb1_L/R
- thumb2_L/R
- fore1_L/R
- fore2_L/R
- fore3_L/R
- middle1_L/R
- middle2_L/R
- middle3_L/R
- third1_L/R
- third2_L/R
- third3_L/R
- little1_L/R
- little2_L/R
- little3_L/R

#### Scale X/Y/Z

Used to compare the target bone's scale against the source bone (if there indeed is a match). Useful when importing a VMD animation file and applying it to your FFXIV Model that has been converted to MMD. How to use:

1) Using MMD Tools, import a MMD Model that works well with the VMD Animation file with a scale of **1.0**:

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/7b12dffc-de9d-4b04-b871-f0da5922133b)

Upon import, the MMD Model will look like a giant. This is FINE. All we want from the MMD Model is to know the scale difference from one of it's bones to one of the FFXIV model's bones.

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/683aa67f-0cf8-4a8e-a422-b7e46709a734)

2) Using this addon, select the source armature (MMD Model), target armature (FFXIV Model), and target armature's bone ('neck' bone is usually a good one to use):

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/f633cc4b-5a38-4601-aa12-33b119f4e322)


In the above picture, 'Z' scale is 0.042. Now we have a good scale that can be used for VMD animation. You can test it's a good scale if you take the MMD model and apply 0.042 to the X,Y, and Z scale to the MMD Armature.

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/32748873-f222-477d-b096-3bc5490fc73c)

We're done with the MMD Model, we just needed it for the scale number, you can delete it now if you'd like.

3) Using MMD Tools, import a VMD Motion file to your FFXIV Model. **Use 0.042 for scale.**

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/09210619-85f4-418f-bafb-842377b63a0d)

All done. When you import the VMD Motion file, you should find that the animation now better closely aligns with your FFXIV Model file.

------ 

### VMD Inspector
![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/e19233ab-914e-48fc-872b-bcf15d71289d)

UNDER CONSTRUCTION

#### Read VMD
Reads a VMD File and outputs the results to the Blender Console Window

#### Compare VMD
Reads a VMD File, compares it against the currently selected armature and outputs the results to the Blender Console Window

![328394567-e30f74de-6168-4e9c-90e5-e7ab78971914](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/0b86d17c-3ede-45bb-b57d-c0b2abbe2cf9)
