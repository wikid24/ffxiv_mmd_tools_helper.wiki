## Joints

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/2be9f179-7797-4f8e-b235-f6a626a6bd21)

Sections:
- [Visibility Shortcuts](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#visibility-shortcuts-2)
- [Joint Select Controls](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#joint-select-controls)
- [Joint Transform Controls](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#joint-transform-controls)
- [Joint Create](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation#joint-create)

------

### Visibility Shortcuts

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/a7982deb-ef97-46e5-ac36-3bb376518b09)

Shortcuts to the MMD Tools show/hide joint, and show/hide joint name respectively.

#### Active Joint / Rigid 1 / Rigid 2

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/77775dca-32ac-426c-8268-7b592cb6c61d)

When a joint is selected, will show the joint name, as well as its two associated rigid bodies. Clicking on the rigid body name will select it.

------

### Joint Select Controls

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/4cfa0691-e87a-42a3-963c-f6230bdc457d)



https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/bc80d732-eb93-4c43-b451-28fc25afc97a



#### Get Joints from Rigid Bodies

When there are **multiple** rigid bodies selected, will scan the armature for **all** the associated joints that are connecting them and select the joints.

#### Vertical Select

When there are **multiple** joints selected, will scan for any rigid bodies that are connected in a **rigid body bone chain** ([see explanation](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation/README.md#rigid-body-bone-chain)) (meaning they are vertically connected) and filter the selection to ONLY these joints.

#### Horizontal Select

When there are **multiple** joints selected, will scan for any rigid bodies that are NOT connected in a **rigid body bone chain** ([see explanation](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation/README.md#rigid-body-bone-chain)) (meaning they are horizontally connected) and filter the selection to ONLY these joints.

------

### Joint Transform Controls

Used to apply bulk changes to multiple selected joints. By default, all of the fields will be populated with the currently **active** joint.

To apply changes, input a value to one of the properties, select the checkbox next to it and press 'OK'

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/402f9c24-7238-469d-af5e-6583fbf78cb9)

------

### Joint Create

#### From Selected Rigid Bodies

Will create joints in bulk when there are 2 or more selected rigid bodies selected. **BUG: Currently only creates multiple joints when they are connected in a rigid body bone chain (meaning, it is a vertical joint). ** This is a **MMD Tools bug**.

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/70c0013d-5efe-4613-b0ba-c4cdca2405fe)

------

#### Create Vertical Joints

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/a7236bfa-bb3a-4f97-a275-2df7e36da535)

Create joints in bulk where there are **multiple** **rigid body bone chains** ([see explanation](https://github.com/wikid24/ffxiv_mmd_tools_helper/tree/master/documentation/README.md#rigid-body-bone-chain) selected, with only joints being created between rigid bodies that have a bone parent & child relationship, with  the option to create a joint for each bone chain's highest parent to a common rigid body that is shared between tham  (such as selecting all the hair rigid bodies and pinning the highest rigid body in each bone chain to the "head" rigid body)

Please be aware that this means that ONLY joints will be created between a rigid body bone's parents and children, meaning that there will be NO joints created between two separate bone chains. To create joints in bulk where there is no bone parent/child relationship refer to the Create Horizontal Joints section below.

Sample video:

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/649d0ff4-9024-4e59-8fc1-6d05f855fe16

------

#### Create Horizontal Joints

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/73a80223-0233-46e6-af55-0ab3d05d3f3e)


Create joints in bulk where there are **multiple** **rigid body bone chains** selected, however there is no hierarchal parent/child relationship between the bones. To do this, all rigid bodies need to share a 1) a common name AND and two numbers in the same position.

**Example rigid body name:** skirt_0_1
- **common name pattern shared on all rigid bodies:** skirt_
- **first number**: 0
- **second number** 1

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/94434e2b-caed-4ee0-b59c-b761f57fd680)


The search criteria (starts w/, contains, ends w/) will specify the **scope** of rigid bodies that need horizontal joints, will need to use the common name pattern to do so upon pressing 'find'.

Upon pressing 'Find', the search results will:
1) Show ALL rigid bodies that contain that common name pattern-- this becomes the scope of rigid bodies that will create  horizontal joints for
2) Show (at minimum) **two** numbers that will indicate if eveything that shares that same number is a 'horizontal' rigid body chain. The two numbers provided will be based on a rigid body within the search scope at random

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/205a3700-0b02-4962-9b91-cf016d0dec53)


Upon selecting one of the two (or more) numbers, a box will be displayed with a **<--previous ** and **next -->** button on it:

![image](https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/69c3b9e0-a32e-4bad-9bc0-424408c70999)


These two arrows will be used to iterate through **all** the  rigid bodies in the search scope that share that same number's position in the rigid body name. This is for **testing** if the correct number position is selected (either the first number or second number in this example.

'Connect ending and starting rigid body' checkbox is to determine if the **starting** rigid body is supposed to have a joint to the **ending** rigid body. If unchecked, no joint will be created between them. This is useful if the selected rigid bodies are supposed to form a **full** circle horizontally, or not.

Upon pressing 'OK' the horizontal joints will be created.

Sample video:

https://github.com/wikid24/ffxiv_mmd_tools_helper/assets/19479648/bf936ddc-c184-42f4-8665-4cf670857cbd