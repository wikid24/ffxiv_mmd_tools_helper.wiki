https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/29e54b12-718e-4ea0-adcd-388f7885a107


So you [imported and rigged your FFXIV character successfully] but you wanna start manually animating your character in blender easily? Not a problem, just apply a MekTools rig! What is a MekTools rig? 

Simple answer: It's an easy way to manually grab these body parts in blender that pulls all of the connected bones _together_

Longer answer: It's a layer of controls (in the form of small geometric lines in blender) that sits _on-top_ of the pre-existing bone structure. The MekTools rig has Forward Kinematics & Inverse Kinematics already applied, so that when you move the controls, it hijack's the model's bone's vertex groups so that you don't need to animate each bone one by one.

# Prerequisites
In addition to having this plugin (FFXIV MMD Tools Helper) installed and running in Blender, you also need:
- [MekTools](https://www.xivmodarchive.com/modid/22780) installed and running (currently I only recommend version 0.35 since it's compatible with Blender V3.x.x, until I've finished updating my addon's code to Blender 4.x.x)


# How to use

1) Import your .fbx file (or use the included sample files)
2) Under Miscellaneous Tools section, press 'Add MekTools Rig'

That's it. You're done :)