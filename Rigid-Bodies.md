## Rigid Bodies

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/c739e6f2-d242-4135-ae82-e810b802a4fc)

Sections:
- [Visibility Shortcuts](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#visibility-shortcuts-1)
- [Active Rigid Body / Bone](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#active-rigid-body--bone)
- [Rigid Body Search](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#rigid-body-search)
- [Bone Chain Select](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#bone-chain-select)
- [Skirt Select](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#skirt-select)
- [Rigid Body Transform](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#rigid-body-transform)
- [Rigid Body Create](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#rigid-body-create)

------

### Visibility Shortcuts

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/15d1c5c8-6d9b-4b27-9d9d-22c3147f3ccb)


#### Hide/Show Rigid Body
Shortcut to the hide/show button on MMD Tools

#### Hide/Show Rigid Body Name
Shortcut to the hide/show button on MMD Tools

#### Hide/Show Mesh
Shortcut to the hide/show button on MMD Tools

#### Enable/Disable Physics
Shortcut to the enable/disable physics button on MMD Tools

------

### Active Rigid Body / Bone

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/5922bc1c-093c-495a-9432-a0b7bd29ada8)


Show the actively selected Rigid body's name, as well as it's connected bone's name. Clicking on the bone name will select the bone in edit mode

------

### Rigid Body Search

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/a84bb65c-3941-4c56-9348-1011821d1324)


Searches for rigid body name(s) based on the parameters provided (starts /w, contains, ends/w)

- 'Find' will deselect all selected objects first before showing the results
- 'Find + Add' is the same as 'Find' but will append the results to the currently selected objects
- 'Trashcan' will clear the 'starts w/', 'contains', and 'ends w/' textboxes

------

### Bone Chain Select

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/eafb1a00-a889-49c9-b8ba-d441bd243216)


#### Up
Based on the 'active' rigid body selected's **bone**, will append the bone's parent's rigid bodies recursively. Useful if you want to apply change in bulk to all the rigid bodies attached to the bones

#### Down
Same as 'Up', but looks for the bone's children recusively.

#### All
It does both 'Up' and 'Down' at the same time

------

### Skirt Select

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/8c5cec5e-dee8-413f-b52c-fa76cc0a66c0)


#### Vertical Skirt Selection

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/0fa35b5e-cc6e-4d1b-a8aa-8a0620ba4e1e)

When the [skirt module](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation/README.md#skirt) is leveraged to create rigid bodies, will select all vertical skirt rigid bodies from the active selection (based on the rigid body object name 'skirt_x_y', it will select any rigid bodies that match the currently active x)

#### Horizontal Skirt Selection

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/a420790d-c875-4c2e-acaa-b089696a2af3)


When the [skirt module](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation/README.md#skirt) is leveraged to create rigid bodies, will select all horizontal skirt rigid bodies from the active selection (based on the rigid body object name 'skirt_x_y', it will select any rigid bodies that match the currently active y)

#### All Skirt Selection

When the [skirt module](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation/README.md#skirt) is leveraged to create rigid bodies, will select all rigid bodies (based on the rigid body object name 'skirt_x_y', it will select any rigid bodies that match the the name 'skirt_')

------

### Rigid Body Transform

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/443629ec-b487-4d66-b9c5-726e5fe36992)


https://user-images.githubusercontent.com/19479648/225210461-c10581d3-ff3d-4fb8-92d8-1bed41de3dac.mp4

------

#### Bulk Apply Rigid Bodies
Used to apply changes to ALL selected rigid bodies. 

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/dc4f98da-7e11-41e4-8be7-62895cbdb552)

By default it will show the values on the ACTIVE rigid body.

Selecting a checkbox will apply that specific parameter to all selected rigid bodies.

------

#### Rigid Body Bone Chain

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/7b30110f-ba6c-497c-826f-8887240758a5)

Used to apply a 'gradient' change to MMD Tools' rigid bodies.

By default it will show the values on the highest parent rigid body (based on the bone structure) as the START value,with the lowest child bone's rigid body as the END value.

Selecting a checkbox will apply that specific parameter to all selected rigid bodies.

For example if there are 3 selected rigid bodies in a bone chain, with the starting value being 1, and the ending value being 2, the rigid bodies values will be:
- Rigid body 1: 1.0
- Rigid body 2: 1.5
- Rigid body 3: 2.0

Can be used when you need to edit multiple rigid bodies' shape at once, such as a skirt that is uniformly shaped at the top, but gradually gets larger and more angular at the bottom.

------

#### All Rigid Body Bone Chains
![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/e0800c28-922b-4b8c-a64a-396ed7bde7c5)

Same as above but applies the values to ALL selected rigid body bone chains. Since each rigid body bone chain has it's own unique start and end value, this doesn't use the 'absolute' values, but rather applies a delta value based on the inputs.

------

### Rigid Body Create

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/b0c1d3f6-93ff-4597-8de6-1735b02b7c8a)

------

#### From Selected Bones
Shortcut to the MMD Tools' Rigid Body Create button:

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/0d63493c-dc82-4b62-9ce6-9cf03d1a75ba)

------

#### From FFXIV Template
Creates a Rigid Body skeletion based on the FFXIV general bone body structure, with all these presets created.
To see the preset values applied to each bone and the values, check out the [Rigid Body Dictionary](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/ffxiv_mmd_tools_helper/data/rigid_body_dictionary.csv)


