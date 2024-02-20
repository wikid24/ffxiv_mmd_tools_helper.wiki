 **Full end-to-end rigging & animation example video (using SAMPLE Au Ra Female)**:

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/28c6c157-e985-466c-a344-8a20e09cc86d

# Prerequisites
In addition to having this plugin (FFXIV MMD Tools Helper) installed and running in Blender, you need:
- an .fbx file exported from TexTools ([Guide](https://github.com/wikid24/ffxiv_mmd_tools_helper/wiki/Export-.fbx-from-Textools-using-Anamnesis)) - There are [other ways](https://www.youtube.com/watch?v=JbkNt51PRyM) to do it but, the guide is by far the fastest and easiest imho.
- a .vmd (MMD animation) file to animate it in Part 2 of this guide

# Part 1: Rigging your FFXIV Character using this plugin

On the **FFXIV MMD** tab
1) On the **Import an FFXIV Model** panel, click on  **Import your model FBX File**
2) Click on **Initialize MMD Structure**
3) With your model's bones (read: armature) selected, on the **Language and Translation** panel, click on "**Mass Rename Bones**" (from FFXIV to MMD English)
4) On the **Bones and IK** panel, select "Run steps 1 to 12" -> **Run**

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/50d0d3d4-1768-4a47-bff4-43ddcdf86f02)

5) Go to **Rigid Bodies** Panel -> Click on **From FFXIV Template**
6) Go to **Joints** Panel -> Click on **From FFXIV Template**

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/37bc5584-05e0-4a81-a5b4-13d07d6bc9db)

**Note: Step 7 skipped because the images are out of date**

8) On the **Bone Morphs (Facial Expressions)** Panel, select your model's race and click on **Generate**

![image](https://user-images.githubusercontent.com/19479648/225119028-099a122f-b3aa-4c36-b400-86c108d210c9.png)

Your character is now rigged and ready for animating using MMD Tools! 

I may suggest saving your Blender file at this point so you can easily switch between different motion files in Part 2 below.

--------------

# Part 2: Animating your FFXIV Character using MMD Tools

**Note: Step 9 skipped because the images are out of date**
 
10) On the Scene Outliner View, click on **New MMD Model**
11) Go to **MMD** tab
12) Under Assembly section click on **All**

![image](https://user-images.githubusercontent.com/19479648/217982914-77067a23-a2ea-47da-99da-ed408d90477b.png)

13) On the Scene Outliner View, click on **n_root**
14) Click on **MMD** tab
15) On the **Scene Setup tab, click on **Motion** -> **Import**

![image](https://user-images.githubusercontent.com/19479648/225124664-93fae3b8-333d-42fc-a6f2-9d236a7643c1.png)

16) Use MMD Tools to import a motion dance VMD file:
    - 'Treat Current Pose as Rest Pose' should be checked

![image](https://user-images.githubusercontent.com/19479648/225125072-ac90a801-1f93-459e-88ce-27d00b4ff651.png)

Your character's **body** will now be animated.

17) On the Scene Outliner View, click on **.placeholder**, and click on **Motion Import** again

![image](https://user-images.githubusercontent.com/19479648/225125745-20c15e22-1201-4f90-b8a1-3af098f26804.png)

18) Use MMD Tools to import a motion dance VMD file:
    - 'Treat Current Pose as Rest Pose' should be checked

![image](https://user-images.githubusercontent.com/19479648/225126409-bc91e8d1-c1da-4632-a6cb-bfb8aa809706.png)

Your character's **face** will now be animated.

19) In the **Scene Setup** panel -> Click on **Rigid Body Physics:** -> **Update World**

![image](https://user-images.githubusercontent.com/19479648/227049123-5c62d250-ece8-4c7f-b11b-de4beb3153f7.png)


20) Press play to watch your character dance. All done!! :D
