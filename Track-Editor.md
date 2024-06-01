# Introduction

The track editor is a place where you can place blocks to build a track. The editor interface in TMUnlimiter has been completely redesigned compared to the editor interface found in the vanilla version of the game.
This is because the old editor interface was too big and did not offer a sensible way to add new functionality. In the new editor interface, a sidebar has been added to the left side.
The sidebar contains *editor modules* that serve different purposes, such as handling block offset, rotation, scaling, etc.

<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/2242434/52b5045a-21a3-4ded-a788-ab1747813061"></td>
    </tr>
    <tr>
        <td align="center"><i>The track editor interface with the labelled parts that will be described later.</i></td>
    </tr>
</table>
<div align="center"></div>

## Shortcuts
There are few new shortcuts implemented in the new track editor:
- Press ``Tab`` to toggle cursor freeze mode.
- Hold ``Left Shift`` key before placing the block to activate the fill mode.
- Press ``Left Shift + Tab`` (when no script module is open) to reset all your block-related settings to default.
- Press ``Left Shift + (1 to 9)`` to open and close the editor module in order of appearance (1 is block offset, 2 is block rotation, and so on).

There are a few more shortcuts that depend on the current script module visibility. They will be introduced later in each script module section.

# Track editor features
## 1. Block Offset and Block Origin
<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/2242434/aa90bbc4-8482-4824-b952-e251790416ef"/></td>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/2242434/fee9fa21-7544-4d06-a918-30eb41ee9d9a"/></td>
    </tr>
    <tr>
        <td align="center"><i>Block offset part of the interface.</i></td>
        <td align="center"><i>Block origin part of the interface.</i></td>
    </tr>
</table>

## 2. Block Rotation
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/e40cd423-8892-4e34-9113-7e9c2dba951e)

## 3. Block Scale
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/ab6885b1-0c8e-4a5d-8662-1016407e8eb1)

## 4. Block Motion
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/176cb10a-3cae-447e-9ed2-5a992f13993a)

## 5. Block Variation
> [!NOTE]
> More information about this menu is available here:
>
> *[Tutorial: Building with Variations & Clips → Understanding Variations](https://github.com/tomek0055/TMUnlimiter/wiki/Tutorial:-Building-with-Variations-&-Clips#understanding-variations)*

![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/3b144af0-122c-4013-a63a-3eb8f9805ea1)

## 6. Block Properties
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/b56b7168-ecf2-4b93-a80b-8101cfe64ad4)
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/c48febe1-b894-4332-a0a4-a4d2ad424ad4)

## 7. Block Visibility
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/dcbf692b-bbad-455b-86f2-9c34303a3ff6)

## 8. Camera Settings
<table align="center">
    <tr>
        <td align="center"><img src="https://github.com/tomek0055/TMUnlimiter/assets/109384329/fb489d52-595a-484f-b38c-9c60445d0ac0"></td>
    </tr>
    <tr>
        <td align="center"><i>The camera settings interface.</i></td>
    </tr>
</table>

## 9. Miscellaneous
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/6fc71e70-1daa-42ab-b0ad-5d10706eb289)

## 10. Parameter Sets
> [!NOTE]
> More information about this menu is available here:
>
> *[Tutorial: Modifying the Vehicle with Triggers & Parameters](https://github.com/tomek0055/TMUnlimiter/wiki/Tutorial:-Modifying-the-Vehicle-with-Triggers-&-Parameters)*

![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/59ae9e37-8904-4caa-954a-f3b08ad91e4d)

## 11. Scripts
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/744ec118-ba37-4bc9-9257-63228ce4f2b6)

## 12. Block Groups
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/73e5c02c-17cc-46a5-a91a-fbae39ee1f44)

## 13. Trigger Groups
> [!NOTE]
> More information about this menu is available here:
>
> *[Tutorial: Modifying the Vehicle with Triggers & Parameters](https://github.com/tomek0055/TMUnlimiter/wiki/Tutorial:-Modifying-the-Vehicle-with-Triggers-&-Parameters)*

![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/d5e77762-fcc8-4056-baea-39b338070afb)
![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/6078540a-317e-4f18-81fa-9e52a80fecc5)

## 14. Donation Button
This button allows you to donate money to the author of TMUnlimiter.

## 15. Embed Block
This button allows you to embed a custom block into a track. This button appears when the user selects a custom block or a block already embedded in the track. Native blocks (such as united blocks or add-on blocks) cannot be embedded into a track. Custom blocks can only be embedded into tracks created with the TMUnlimiter 2.0 track version, otherwise the button will not appear.

## 16. Hierarchy Pager
The hierarchy pager appears when the current hierarchy (the level you are on) has more than 9 entries. There is no limit to the number of pages you can have.

## 17. Track Information
Basic information about the track currently being edited, from top to bottom: Track name, author login, author time and track weight.

# Other track editor features
## 1. Fill mode
## 2. Trigger block
> [!NOTE]
> More information about this block is available here:
>
> *[Tutorial: Modifying the Vehicle with Triggers & Parameters](https://github.com/tomek0055/TMUnlimiter/wiki/Tutorial:-Modifying-the-Vehicle-with-Triggers-&-Parameters)*

![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/94ce3d84-8b98-4cf6-95c4-21ed1c69074a)

## 3. Clip block
> [!NOTE]
> More information about this block is available here:
>
> *[Tutorial: Building with Variations & Clips → Clips](https://github.com/tomek0055/TMUnlimiter/wiki/Tutorial:-Building-with-Variations-&-Clips#clips)*

![image](https://github.com/tomek0055/TMUnlimiter/assets/109384329/c7533857-b7dc-4c84-80c6-d78ed08df121)
