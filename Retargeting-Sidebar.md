
# 3D Viewport -> Retargeting Sidebar

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/5ac212ed-45ce-4413-b5f4-e81c81445ec1)

Additional controls and tools for the [Animation Retargeting addon](https://github.com/Mwni/blender-animation-retargeting). **2.1.0 or later must be installed to see these controls**

Sections:
- [Add Bone Mapping](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#add-bone-mapping)
- [Rest Position Adjustments](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#rest-position-adjustments)

------

## Add Bone Mapping

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/89cee7ed-3153-4a40-b537-b1f6c9b27391)

Displayed when entering 'Bone Mapping Mode' in the animation retargeting addon.

Sections:
- [Mapping Controls](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#mapping-controls)
- [Add Mapping by Bone Type](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#add-mapping-by-bone-type)

------

### Mapping Controls

Used for additional control while updating/adding bone mappings from source armature to target armature

![a4e7323c-fdef-4ee5-99be-20f5c1fae979](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/8303c083-3e03-4825-93e9-e230e205b034)

Controls:
- **Active bone name**: Will display the bone name AND if this bone name exists on the [metadata dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/blob/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv), will display a description of the bone as well _in English_.
- **Set as Target**: Set the target bone based on what is the 'active' bone on the viewport
- **Target bone name**: Click on it to set this bone as the active bone in the viewport (useful if all the bones are in Japanese and it's hard to know visually which bone is actually mapped)
- **Find source bone**: Click on it to automatically find the source bone (based on what is on the target bone field). Uses the [metadata dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/blob/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv) to find a bone names on the same row
- **Source bone name**: Click on it to set this bone as the active bone in the viewport (useful if all the bones are in Japanese and it's hard to know visually which bone is actually mapped)
- **Clear The Mapping List**: Wipes the entire mapping list.

Video:

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/a47f58b8-e930-468f-8e79-aa36f1f77b86

------

### Add Mapping by Bone Type

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/461d3c67-8d62-452f-bed2-20dc87921481)

Used to **bulk add** bone mappings. Leverages the [metadata dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/blob/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv) to find a matching bone between the source armature and target armature.

'All' will look for any matching bone on the metadata dictionary on the same row, but the other groups are based on the 'animation_retargeting_group' column for bone names on the same row in the metadata dictionary.

Video:

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/40e91e5e-a95f-482e-b370-539330fe0eb7


------

## Rest Position Adjustments

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/b302bfea-a0f3-4062-a593-a899ed1a7060)

Sections:

- [Reset Armature Pose](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#reset-armature-pose)
- [Apply Rotation to Target](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#apply-rotation-to-target)

------

### Reset Armature Pose

Resets the source or target armature to the original rest pose.

------

### Apply Rotation to Target

Will look for source bones and target bones of the same name on the [metadata dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/blob/master/ffxiv_mmd_tools_helper/data/bones_metadata_ffxiv_dictionary.csv), and if found on the same row, will apply a copy rotation modifier to the target armature's bones, as well as set the bone roll to match the source armature's bone roll. Used for automating the the rest pose position in Animation Retargeting Addon.

Controls:

- **Upper Arms**:
    - looks for equivalent of 'arm_L/R' bones on source armature.
    - Also copies source armature's bone roll from the _parent bone_ to target armature's _parent bone_ to prevent any copy rotation issues.
- **Forearms**:
    - looks for equivalent of 'elbow_L/R' bones on source armature.
- **Wrists**:
    - looks for equivalent of 'wrist_L/R' bones on source armature.
- **Hands**:
    - looks for equivalent of 'thumb1_L/R','thumb2_L/R','fore1_L/R','fore2_L/R','fore3_L/R','middle1_L/R','middle2_L/R','middle3_L/R','third1_L/R','third2_L/R','third3_L/R','little1_L/R','little2_L/R','little3_L/R' bones on source armature.
- **Upper Legs**:
    - looks for equivalent of 'leg_L/R' bones on source armature.
    - Also copies source armature's bone roll from the _parent bone_ to target armature's _parent bone_ to prevent any copy rotation issues.
- **Lower Legs**:
    - looks for equivalent of 'knee_L/R','knee_2_L/R' on the source armature.
    - Special handling for this because most source MMD models _do not_ have a knee_2_L/R, so if that occurs, it will reset target armature's knee_2_L/R back to rest position.
- **Feet**:
    - looks for equivalent of 'ankle_L/R' bones on source armature.
- **Toe**:
    - looks for equivalent of 'toe_L/R' bones on source armature.
 
- **Reset bone on Target Armature if Source Bone not found**: If checked, does exactly what it says upon pressing any of the above buttons.

Video:

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/4037f90e-61cf-4a5c-b58a-6f805a679689
